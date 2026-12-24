---
title: Deployment
parent: AuditFlow
grand_parent: Core Platform
nav_order: 3
---

# Deployment

AuditFlow runs the same way locally, on Kubernetes and on managed cloud infrastructure; only the discovery mode and the backing services change, the message broker included: [RabbitMQ, Amazon SQS or NATS JetStream](#choose-a-message-broker).

## Docker Compose

Compose profiles cover local iteration, observability and the Amazon SQS and NATS brokers:

| Command | Stack | When to use |
|---------|-------|-------------|
| `docker compose up --build -d` | 3 services + RabbitMQ + Valkey + Cerbos + ClickHouse | Same stack as Kubernetes minus the gateway; Redis-backed dedup, queryable sink |
| `docker compose -f docker-compose.yml -f docker-compose-observability.yml up --build -d` | Stack + OTel Collector + Tempo + Loki + Prometheus + Grafana | Full telemetry, fast iteration |
| `docker compose -f docker-compose.yml -f docker-compose-sqs.yml up --build -d` (`just up sqs`) | Stack with the backend on Amazon SQS, served locally by [ElasticMQ](https://github.com/softwaremill/elasticmq) on port 9324 | Try or develop against the SQS broker without an AWS account |
| `docker compose -f docker-compose.yml -f docker-compose-nats.yml up --build -d` (`just up nats`) | Stack with the backend on NATS JetStream; client port 4222, monitoring on port 8222 | Try or develop against the NATS broker |

Build the backend jar first with `mvn -B clean package -DskipTests -pl auditflow-be -am`.

```bash
cp .env.example .env   # optional: only needed for custom RabbitMQ credentials
docker compose -f docker-compose.yml -f docker-compose-observability.yml up --build -d
```

Observability overlay URLs:

| URL | Credentials | Purpose |
|-----|-------------|---------|
| http://localhost:3000 | admin / admin | Grafana — pre-provisioned AuditFlow Overview dashboard |
| http://localhost:9090 | — | Prometheus query UI |
| http://localhost:3100 | — | Loki API (use Grafana for UI) |
| http://localhost:3200 | — | Tempo API (use Grafana for UI) |

## Kubernetes

AuditFlow supports Kubernetes-native service discovery. Set `discovery.mode: kubernetes` and the backend resolves transformer and sink service IPs via the fabric8 `KubernetesClient` at runtime — no hardcoded URLs in Deployment specs.

```yaml
# application.yml or JAVA_OPTS in your Deployment
transformer:
  discovery:
    mode: kubernetes
    namespace: auditflow
    service-name: auditflow-transformer

sink:
  discovery:
    mode: kubernetes
    namespace: auditflow
    service-name: auditflow-sink
```

Health probes are ready to use out of the box:

```yaml
livenessProbe:
  httpGet:
    path: /live       # Python services; use /actuator/health for the Java backend
    port: 8081
readinessProbe:
  httpGet:
    path: /ready
    port: 8081
```

Custom sinks and transformers can be injected at runtime via a ConfigMap or volume — no image rebuild required:

```yaml
volumeMounts:
  - name: custom-sinks
    mountPath: /home/l64user/sinks_bootstrap
volumes:
  - name: custom-sinks
    configMap:
      name: my-sink-plugins
```

> Helm charts are published from [`labs64.io-helm-charts`](https://github.com/Labs64/labs64.io-helm-charts): `helm repo add labs64io https://labs64.github.io/labs64.io-helm-charts`, then `labs64io/auditflow` for AuditFlow alone or `labs64io/labs64io-ecosystem` for the platform. Its `install.sh` puts the whole stack on a cluster and verifies it; see [Deploy to your Kubernetes cluster](https://labs64.io/docs/getting-started/deploy-to-kubernetes/).

## Choose a message broker

AuditFlow buffers every accepted event on a message broker until each matching pipeline has delivered
it. Three brokers are supported; `auditflow.broker.type` picks one. Pipelines, tenants, retries, the
per-tenant DLQ and the `/actuator/dlq/<tenantId>` endpoint behave the same on all of them.

| | RabbitMQ (`rabbitmq`, default) | Amazon SQS (`sqs`) | NATS JetStream (`nats`) |
|---|---|---|---|
| Runs as | Your broker: the chart's in-cluster RabbitMQ, Amazon MQ for RabbitMQ, CloudAMQP, … (RabbitMQ 4.x, AMQP 0-9-1, no plugins) | AWS-managed queues; nothing to run, size or patch | Your NATS server or cluster with JetStream and file storage |
| Credentials | `SPRING_RABBITMQ_USERNAME` / `SPRING_RABBITMQ_PASSWORD` (a Kubernetes Secret) | None: the AWS SDK default chain, on EKS the pod's IAM role (IRSA or EKS Pod Identity) | User and password, token, `.creds` file, NKey seed (a Kubernetes Secret) or a client certificate |
| Largest event | Limited by the gateway (2.5 MB request body) | About 1 MiB (SQS's message limit, minus room for AuditFlow's headers); larger events are rejected with `413` | The server's `max_payload` (1 MiB by default), minus the same room; larger events are rejected with `413` |
| Retention | Until delivered, replayed or purged, DLQ entries included | 14 days at most (SQS's limit), DLQ entries included: replay or purge them within that time | Until delivered, replayed or purged; optionally ingested events stay for a set time, for replay |
| Retries 5 s … 3 h | Delay queues with a message TTL | Per-message delivery delays; delays over SQS's 15 minutes are re-parked in 15-minute steps | One subject and consumer per delay; due messages move back to the delivery stream |
| Cost | The broker's instance, always on | Per request: long-polling consumers plus a few requests per event | The servers' instances, always on |

### RabbitMQ

The default. Point `spring.rabbitmq` at your broker and give AuditFlow its user:

```yaml
applicationYaml:
  spring:
    rabbitmq:
      host: rabbitmq.internal.example.com
      port: "5671"
      ssl:
        enabled: true     # Amazon MQ accepts AMQPS on 5671 only
secrets:
  data:
    SPRING_RABBITMQ_USERNAME: auditflow
    SPRING_RABBITMQ_PASSWORD: <password>
```

AuditFlow declares its exchanges and queues itself on startup (`labs64-audit-topic`,
`labs64-audit-delivery`, `labs64-audit-delay.<seconds>s`, `labs64-audit-dlq.<tenant>`,
`labs64-audit-quarantine`). Its user needs configure, write and read rights on them. Set
`auditflow.broker.queue-type: quorum` for replicated queues on a multi-node broker.

### Amazon SQS

```yaml
applicationYaml:
  auditflow:
    broker:
      type: sqs
      sqs:
        region: eu-west-1               # empty: the SDK default (AWS_REGION, set by IRSA / Pod Identity)
        queue-prefix: auditflow-prod-   # at most 40 characters of [A-Za-z0-9_-]
        create-queues: true
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<account>:role/<auditflow-role>
networkPolicy:
  extraEgress:                          # the SQS endpoint on 443 (or your SQS VPC endpoint)
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - protocol: TCP
          port: 443
```

The queues, all standard queues named after the prefix:

| Queue | Holds |
|---|---|
| `<prefix>ingest` | Accepted events, consumed by the router |
| `<prefix>ingest-dlq` | Events the router could not handle after three attempts |
| `<prefix>delivery` | One message per event and pipeline; retries wait here as delayed messages |
| `<prefix>quarantine` | Events AuditFlow could not evaluate (unparseable, tenant not routable); nothing consumes it |
| `<prefix>dlq-<tenant>` | One per tenant: deliveries that failed for good, with reason and last error |

With `create-queues: true` (default) AuditFlow creates any of them that is missing, with SQS-managed
encryption and 14 days' retention; a queue that exists is used as it is, so you can create the fixed
four yourself (for example in Terraform, with your own encryption key and alarms). Tenant DLQs are
always created on a tenant's first dead-letter: with `create-queues: false` create each tenant's DLQ
beforehand. A tenant id that SQS cannot carry in a name (a `.`, or too long for SQS's 80 characters)
gets a sanitized name with an 8-character hash suffix.

The IAM policy of AuditFlow's role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "sqs:SendMessage", "sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:ChangeMessageVisibility",
      "sqs:GetQueueUrl", "sqs:GetQueueAttributes", "sqs:CreateQueue"
    ],
    "Resource": "arn:aws:sqs:<region>:<account>:<queue-prefix>*"
  }]
}
```

`sqs:CreateQueue` is needed for the tenant DLQs, unless you create them yourself. A queue with a
customer-managed KMS key also needs `kms:GenerateDataKey` and `kms:Decrypt` on that key.

Further `auditflow.broker.sqs` settings, rarely changed:

| Property | Default | Purpose |
|---|---|---|
| `endpoint` | empty | An SQS-compatible endpoint instead of AWS (ElasticMQ, LocalStack) |
| `wait-time` | `PT10S` | Long-poll wait of one receive (1–20 s): longer means fewer empty receives, a slower shutdown |
| `delivery-visibility-timeout` | `PT10M` | How long a received delivery batch stays invisible to other pods; must cover the batch's sink calls |
| `ingest-visibility-timeout` | `PT1M` | The same for the ingest queue |
| `scan-visibility-timeout` | `PT5M` | How long a DLQ inspect, replay or purge holds the entries it looked at |
| `message-retention` | `P14D` | Retention of the queues AuditFlow creates |
| `max-connections` | `100` | HTTP connections to SQS per pod |

**Before you go live on SQS:**

- Alarm on every DLQ queue (`ApproximateNumberOfMessagesVisible` > 0) **and** on its age
  (`ApproximateAgeOfOldestMessage`, e.g. above 7 days): SQS deletes an entry nobody replayed or purged
  after 14 days, and with it the only copy of that delivery.
- Alarm on `<prefix>quarantine` and on a backlog in `<prefix>ingest` and `<prefix>delivery`.
- Tell publishers that an event above about 1 MiB is rejected with `413` and must not be retried.

### NATS JetStream

Set the broker and its credentials as environment variables; they win over `applicationYaml`:

```yaml
env:
  - name: AUDITFLOW_BROKER_TYPE
    value: nats
  - name: AUDITFLOW_BROKER_NATS_SERVERS
    value: nats://nats.messaging.svc.cluster.local:4222    # comma-separated for several
  - name: AUDITFLOW_BROKER_NATS_STREAMS_REPLICAS
    value: "3"                                             # on a cluster of 3 or more servers
secrets:
  data:
    AUDITFLOW_BROKER_NATS_USERNAME: auditflow
    AUDITFLOW_BROKER_NATS_PASSWORD: <password>
networkPolicy:
  extraEgress:                          # the NATS client port
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: messaging
      ports:
        - protocol: TCP
          port: 4222
```

**Authentication.** Set exactly one of these, from a secret. Without any, and without a client certificate,
AuditFlow does not start.

| Variable | Mechanism |
|---|---|
| `AUDITFLOW_BROKER_NATS_USERNAME`, `AUDITFLOW_BROKER_NATS_PASSWORD` | User and password |
| `AUDITFLOW_BROKER_NATS_TOKEN` | Token |
| `AUDITFLOW_BROKER_NATS_CREDENTIALS` | The content of a `.creds` file (JWT and NKey) |
| `AUDITFLOW_BROKER_NATS_CREDENTIALS_FILE` | The path of a mounted `.creds` file, read again on every reconnect |
| `AUDITFLOW_BROKER_NATS_NKEY_SEED` | NKey seed |

**TLS.** `AUDITFLOW_BROKER_NATS_TLS_ENABLED=true` requires TLS with a certificate from a public CA. For a private
CA or a client certificate, define a Spring Boot SSL bundle and name it. The certificate must match the server's
host name.

```yaml
applicationYaml:
  spring:
    ssl:
      bundle:
        pem:
          nats:
            truststore:
              certificate: file:/etc/nats/ca.crt
            keystore:                              # only for mutual TLS
              certificate: file:/etc/nats/tls.crt
              private-key: file:/etc/nats/tls.key
  auditflow:
    broker:
      nats:
        tls:
          bundle: nats
```

**Streams.** AuditFlow creates what is missing on first use, and never changes a stream that exists:

| Stream | Subject | Holds |
|---|---|---|
| `labs64-audit-ingest` | `labs64.audit.ingest` | Accepted events, until routed |
| `labs64-audit-delivery` | `labs64.audit.delivery` | One message per event and pipeline |
| `labs64-audit-delay` | `labs64.audit.delay.<seconds>s` | Retries and deferrals, until due |
| `labs64-audit-dlq` | `labs64.audit.dlq.<tenant>` | Dead-lettered deliveries of all tenants, one subject each |
| `labs64-audit-ingest-dlq` | `labs64.audit.ingest-dlq` | Events the router could not handle |
| `labs64-audit-quarantine` | `labs64.audit.quarantine` | Events that cannot be evaluated |

All pods share the durable consumers `auditflow-ingest`, `auditflow-delivery` and `auditflow-delay-<seconds>s`, so
the position survives restarts. In a tenant's subject, every character outside `[A-Za-z0-9_-]` is written as `=XX`
(hex): `a.b` becomes `a=2Eb`.

The user needs to publish to `labs64.audit.>` and `$JS.API.>` and `$JS.ACK.>`, and to subscribe to `_INBOX.>`. To
create the streams and consumers yourself, set `streams.create: false`; work-queue retention for ingest, delivery
and delay, `discard: new`, explicit acks and unlimited redelivery (`max_deliver: -1`) are required, or events can be
lost.

Settings below `auditflow.broker.nats`:

| Property | Default | Purpose |
|---|---|---|
| `streams.name-prefix`, `streams.subject-prefix` | `labs64-audit-`, `labs64.audit.` | Names, e.g. for several installations on one server |
| `streams.replicas` | `1` | Copies of each stream; 3 on a cluster |
| `streams.max-bytes` | `-1` | Size limit per stream. A full stream refuses new messages (`503` at ingest), it never drops old ones |
| `streams.dlq-max-age` | `PT0S` | Age limit of the DLQ and quarantine streams; `PT0S` keeps entries until replayed or purged |
| `streams.ingest-retention`, `streams.ingest-max-age` | `workqueue`, `P7D` | `limits` keeps routed events for the max age, for replay |
| `consumers.ingest-durable`, `consumers.ingest-start-time` | `auditflow-ingest`, empty | See the replay below |
| `consumers.ingest-ack-wait`, `consumers.delivery-ack-wait` | `PT1M`, `PT10M` | When an unacknowledged message is handed out again; the delivery value must cover a batch's sink calls |
| `consumers.max-ack-pending` | `5000` | Unacknowledged messages of all pods per stage; keep it above pods × delivery concurrency × batch size |
| `connection-timeout`, `reconnect-wait`, `ping-interval` | `PT5S`, `PT2S`, `PT30S` | Connection behaviour; reconnects are unlimited |

**Replaying ingested events.** The DLQ replay works as on every broker. To send *already routed* events through the
pipelines again, for example to a new sink, run with `streams.ingest-retention: limits` beforehand. Then set
`consumers.ingest-durable` to a new name and `consumers.ingest-start-time` to an instant (`2026-12-01T00:00:00Z`),
and keep the new name. Deliveries that succeeded within `auditflow.idempotency.done-ttl` (48 h) are skipped; older
ones are delivered again, so the sinks must tolerate a repeated `event_id`. With `limits`, an event that is not
routed within the max age is lost: keep it well above the longest outage you want to survive.

**Metrics.** `/actuator/health` has a `nats` component. Every pod reports the same backlog, so aggregate with `max`:

| Metric | Meaning |
|---|---|
| `auditflow_nats_connected`, `auditflow_nats_reconnects_total` | Connection of this pod |
| `auditflow_nats_consumer_pending{stage}` | Lag: messages no consumer has received yet (`ingest`, `delivery`, `delay`) |
| `auditflow_nats_consumer_ack_pending{stage}` | Messages in work; for `delay`, parked ones |
| `auditflow_nats_consumer_redelivered{stage}` | Of those, handed out more than once |
| `auditflow_nats_stream_messages{stream}` | Entries in `dlq`, `ingest-dlq` and `quarantine` |

**Before you go live on NATS:**

- Use file storage on persistent volumes and 3 replicas. A single server acknowledges a message before it is
  synced to disk (`sync_interval`, 2 minutes by default), so a power loss there can lose acknowledged events; set
  `sync_interval: always` if you must run one server.
- Alarm on `auditflow_nats_stream_messages`, on a growing `auditflow_nats_consumer_pending`, on
  `auditflow_nats_connected == 0` and on the server's JetStream storage.
- Tell publishers that an event above the server's `max_payload` is rejected with `413` and must not be retried.

### Switching brokers

The broker holds every event that is accepted but not yet delivered, including retries that are due
up to 3 hours later. Before you point a running AuditFlow at another broker, replay or purge the DLQ
entries (`/actuator/dlq/<tenantId>` only reads the active broker); after the switch, keep the old broker
until its delivery and delay queues are empty, since nothing consumes them any more.

## Cloud-managed infrastructure

Swap any self-hosted component for a managed cloud service — pipeline behaviour is unchanged:

| Component | Cloud alternatives |
|-----------|--------------------|
| Message broker | Amazon SQS ([`type: sqs`](#amazon-sqs)), Amazon MQ for RabbitMQ, CloudAMQP |
| Redis (idempotency) | ElastiCache, Azure Cache for Redis, Memorystore |
| Log storage | Amazon OpenSearch Service, Grafana Cloud Loki |
| Archive storage | Amazon S3, Google Cloud Storage, Azure Blob Storage |
| Metrics / traces | Grafana Cloud, Datadog, Honeycomb |

The cloud sinks (`aws_s3_sink`, `aws_cloudwatch_sink`, `gcs_sink`, `azure_blob_sink`) read connection details from `sink.properties`, resolved from environment variables — no credentials in configuration files.

## Running without Redis

Redis is used only for idempotency and deduplication, and for multi-replica rate limiting. A single-replica
deployment that needs neither can skip running Redis. (The bundled
`docker-compose.yml` stack does run Valkey, so that local behaviour matches Kubernetes.) To run
without it via the Helm chart, set:

```yaml
applicationYaml:
  auditflow:
    idempotency:
      store: memory
  tenants:
    ratelimit:
      backend: in-memory
  spring:
    autoconfigure:
      exclude:
        - org.springframework.boot.data.redis.autoconfigure.DataRedisAutoConfiguration
        - org.springframework.boot.data.redis.autoconfigure.DataRedisReactiveAutoConfiguration
        - org.springframework.boot.data.redis.autoconfigure.health.DataRedisHealthContributorAutoConfiguration
        - org.springframework.boot.data.redis.autoconfigure.health.DataRedisReactiveHealthContributorAutoConfiguration
```

All four exclude entries are required together — Spring Boot still instantiates a Redis
connection factory (and its health indicator, which will report `DOWN` against an unreachable
Redis) if only `idempotency.store`/`ratelimit.backend` are switched without also excluding the
auto-configuration classes.

Running more than one replica without Redis is not supported: rate-limiting falls back to
per-process in-memory counters, so each replica enforces its own independent quota instead of a
shared one.
