---
title: Architecture Overview
parent: Overview
nav_order: 3
---

# Architecture Overview

This page outlines the core architectural principles and flows of the Labs64.IO ecosystem. The platform is a set of independent services deployed behind one authenticated gateway, each with an OpenAPI contract. Each service owns its API, its data and its release cycle. The platform supplies what they share: identity and access control, tenant isolation, audit delivery, observability and deployment packaging. You can adopt one service or all of them.

![Labs64.IO platform: clients reach the services through Traefik and the Auth Gateway, which verifies tokens with the OIDC provider and asks the Cerbos policy decision point; services keep their data in PostgreSQL and Redis, Payment Gateway sends audit events to AuditFlow, AuditFlow buffers them on a message broker and delivers them to audit stores, and Reporting reads what those stores hold](./diagrams/platform.svg)

## Principles

1. **Authenticate once, at the edge.** Services never see a token. They see only the identity context that the edge issued for the request.
2. **One policy source.** Each service's OpenAPI contract declares who may call which operation. The build generates authorization policy and gateway routing from it.
3. **Fail closed.** An invalid token, an unknown route or an unreachable decision point rejects the request.
4. **Every record has a tenant.** Requests, database rows and audit events carry the tenant they belong to.
5. **Services own their data.** No service reads another service's database. Services integrate through APIs. The stores AuditFlow delivers to are not a service's database: [Reporting](../modules/reporting/index.md) reads them, read-only, with its own credentials and row policies.
6. **Contracts first.** APIs are OpenAPI documents, and the build generates server code from them.
7. **Operations belong to the deployment.** Telemetry, secrets and network policy come from the deployment configuration, not from service code.

## Request Flow

Every external request crosses the edge before it reaches any application code. Traefik is the ingress controller. It removes any identity headers the client sent, then, for every protected route, delegates authentication and authorization to the [Auth Gateway](../modules/auth-gateway/index.md) (the `authgateway` chart) through ForwardAuth. Public routes, such as a module's OpenAPI document or its static UI, skip that check. The Auth Gateway verifies the token and asks the Cerbos policy decision point (PDP).

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant T as Traefik
    participant AG as Auth Gateway (edge)
    participant PDP as Cerbos PDP
    participant M as Service

    C->>T: request with Bearer token
    T->>T: remove inbound identity headers
    T->>AG: ForwardAuth
    AG->>AG: match the operation, verify the token
    AG->>PDP: may this caller reach this operation?
    PDP-->>AG: allow
    AG-->>T: 200 with trusted identity headers
    T->>M: request with trusted headers
    M->>PDP: may this caller act on this resource?
    PDP-->>M: allow
    M->>M: business logic on tenant-scoped data
    M-->>C: response
```

A request without a token on a protected operation gets `401`. A request that matches no known operation, or that the PDP denies, gets `403`, and Traefik returns that answer to the client without calling the service.

## Identity and access

Several points enforce authorization, and one service decides it. Every check goes to the same central Cerbos PDP and evaluates the same generated policy.

| Enforcement point | Where | Checks |
|---|---|---|
| Edge | [Auth Gateway](../modules/auth-gateway/index.md) | Is the token valid, and may this caller reach this operation at all? |
| Domain | Inside each Java service, through annotations generated from the contract (`@RequireTenant`, `@RequireScopes`, `@Authorize`) | Does the request carry the required tenant and scopes, and may this caller perform this action on this resource? |
| Data | In services that adopt it, such as the Checkout purchase-order list | Which rows may this caller see? The service turns the PDP's query plan into a database filter. |

`@RequireTenant` and `@RequireScopes` check the identity context inside the service. `@Authorize` asks the PDP about the specific resource, for example one purchase order or one payment, and denies the request when the PDP cannot be reached.

### The identity context

After a successful edge check, the service receives the caller's identity, scopes and tenant, plus a request ID, as trusted headers, and nothing else about the caller. The Auth Gateway sets them on every successful check and cleans each value, so a value the client sent never survives. A caller with no user of its own, such as a service acting on its own behalf, is identified as a service principal. The [Commons](https://github.com/Labs64/labs64.io-commons) auth-context libraries for Java and Python read this context, reject a request to a protected path that has no user with `401`, and pass it on in outbound calls. The [Auth Gateway](../modules/auth-gateway/index.md#upstream-trusted-headers) page lists the headers and their rules.

### Policy from the contract

Each operation in a service's OpenAPI document can carry an `auth` block under the `x-labs64` extension, with the required scopes (`scopes`), whether a tenant is required (`tenant: true`) and, for resource-level checks, a `resourceType`:

```yaml
x-labs64:
  auth:
    tenant: true
    scopes:
      - payment-provider:read
```

An operation that declares none of these is public. At build time this block generates three things:

- the domain annotations on the service's generated API interfaces,
- the Cerbos policies and schemas that the PDP loads,
- the routing manifest that the Auth Gateway uses to match a request to an operation.

Routing, edge policy and service checks therefore come from the same source and cannot disagree. See [OpenAPI contracts](../reference/openapi.md) for where each contract lives.

### Service-to-service calls

Services call each other directly inside the cluster, through the target's Kubernetes Service, not through Traefik. A service acting on its own behalf passes the same identity context and identifies itself as a service principal. For example, Payment Gateway sends audit events to AuditFlow as `svc:payment-gateway`, with the scopes from its integration configuration (`audit-event:write` by default) and the tenant of the payment it reports. The calling service never forwards the original end user as the authenticated caller. The PDP gives every `svc:` caller the `service` role.

### Trust boundary

Only the edge is reachable from outside the cluster. Inside the cluster, services trust the identity headers they receive, so any workload that can reach a service directly can forge them. Kubernetes NetworkPolicies close this path by admitting only Traefik and named caller services to each service's API port. The platform does not verify in-cluster callers cryptographically (no mTLS or workload identity).

Public operations, such as payment provider webhooks, carry no user identity. The owning service checks their authenticity itself. Payment Gateway, for example, verifies the provider's webhook signature and takes the tenant from the stored payment, never from the webhook payload.

**Before you go live:**

- Turn on NetworkPolicies. The module charts ship with `networkPolicy.enabled: false`. Without them, any pod in the cluster can call a service with forged identity headers, and AuditFlow's unauthenticated `/actuator` endpoints, including the dead-letter purge, are reachable.
- Keep every service behind Traefik. A route that bypasses the Auth Gateway passes client-supplied identity headers straight to the service.

See [Security & Compliance](../operate-manage/security-compliance.md) for the full deployment checklist.

## Event-Driven Architecture

Services call each other synchronously over REST when the caller needs an answer. Whatever has merely happened travels as an event over the platform's messaging backbone instead. A service publishes an event once, without knowing who will use it. The backbone stores the event durably, and each consumer receives it independently and at its own pace, so a slow or failing consumer never holds up the service that produced the event. Every event carries the tenant it belongs to, and delivery stays scoped to that tenant.

```mermaid
flowchart LR
    subgraph Producers
        P1[Service]
        P2[Service]
    end
    
    B[("Messaging backbone<br/>durable, tenant-tagged events")]
    
    subgraph Consumers
        C1[Consumer]
        C2[Consumer]
    end
    
    P1 -->|"publish"| B
    P2 -->|"publish"| B
    B -->|"deliver"| C1
    B -->|"deliver"| C2
```

Services and consumers integrate only through APIs and events. No service reads another service's database.
    
[AuditFlow](../modules/auditflow/index.md) is an example of a module built this way. Services send it audit events over its HTTP API as an authenticated service principal. AuditFlow stores each event on its message broker before it answers, and then routes the event through the pipelines of the event's tenant to the configured sinks. It routes events and does not store them: the sinks are the systems of record, and [Reporting](../modules/reporting/index.md) answers read-only queries over what the sinks stored, limited to the caller's scope. See [Choose a message broker](../modules/auditflow/deployment/index.md#choose-a-message-broker) for the broker options.

## Multi-Tenancy
    
The tenant comes from the token and travels with the request as trusted context. Each service stores the tenant in a `tenant_id` column on every row and scopes every query by it. Each service has its own database and its own credentials. AuditFlow routes an event only through the pipelines its tenant owns, with a quota, sink credentials and a dead-letter queue per tenant. Events without a tenant belong to the reserved `_platform` pseudo-tenant.

```mermaid
flowchart LR
    req["Request<br/>tenant: acme"] --> svc["Service"]
    svc --> db[("Service database<br/>rows with tenant_id = acme")]
    svc -->|"audit event, tenant acme"| af["AuditFlow"]
    af --> pa["acme pipelines"]
    pa --> sa[("acme sinks")]
```

See [Scaling & Multi-Tenancy](../operate-manage/scaling-multi-tenancy.md).

## Observability Pipeline

Observability is infrastructure-owned. Services do not carry OpenTelemetry SDKs. Instead, the OpenTelemetry Java agent (Java services) and `opentelemetry-instrument` (Python services) attach at runtime when the deployment turns observability on.
    
```mermaid
flowchart LR
    subgraph Workloads
        J["Java Service<br/>(OTel Java Agent)"]
        P["Python Service<br/>(opentelemetry-instrument)"]
    end
    
    COL[OTel Collector]

    subgraph Backends
        TEMPO["Tempo (Traces)"]
        LOKI["Loki (Logs)"]
        PROM["Prometheus (Metrics)"]
    end

    GRAF["Grafana (Dashboards)"]

    J -->|"OTLP"| COL
    P -->|"OTLP"| COL
    J -. "Micrometer /actuator/prometheus" .-> PROM

    COL --> TEMPO
    COL --> LOKI
    COL --> PROM

    TEMPO --> GRAF
    LOKI --> GRAF
    PROM --> GRAF
```

The same image runs with observability on or off. One Helm value, `observability.enabled`, switches it, and no rebuild is needed. Java services expose their metrics through Micrometer at `/actuator/prometheus` in both modes. See [Monitoring & Observability](../operate-manage/monitoring-observability.md).

[Monitoring & Observability](../operate-manage/monitoring-observability.md) shows how to collect these signals in each deployment, and which alerts tell you that events are not arriving.

## Deployment Architecture

Every service ships as a container image and a Helm chart. The `labs64io-ecosystem` umbrella chart installs them together.

```mermaid
flowchart TB
    subgraph Local Evaluation
        DC[Docker Compose] -->|Runs| M1[One module and its dependencies]
    end

    subgraph Kubernetes Development
        K3D[k3d Cluster] -->|Helm Deploy| E1[Full Ecosystem]
    end

    subgraph Production
        K8S[AWS EKS or any Kubernetes cluster] -->|Helm umbrella chart| E2[Full Ecosystem]
        E2 --> PG_DB[("Managed PostgreSQL")]
        E2 --> BROKER[("Message broker")]
        E2 --> CACHE[("Redis or Valkey")]
    end
```

The module charts bundle no data stores. The umbrella chart installs in-cluster ones by default, which is enough for evaluation. In production you turn those off and point the services at your own identity provider, data stores and secrets.

See **[Get Started](../getting-started/index.md)** for deployment instructions and **[Operate & Manage](../operate-manage/index.md)** for the production operating model.
