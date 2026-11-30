---
title: Operations
parent: AuditFlow
grand_parent: Core Platform
nav_order: 8
---

# Operations: health, metrics and limits

The endpoints, metrics and limits to know when you run AuditFlow. For confirms, retries, backpressure and the dead-letter queue, see the [Delivery model](../delivery-model/index.md); for problems, see [Troubleshooting](../troubleshooting/index.md).

## Backend endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /actuator/health` | Liveness and readiness |
| `GET /actuator/metrics` | All registered metrics |
| `GET /actuator/prometheus` | Prometheus scrape endpoint |
| `GET /actuator/dlq/{tenantId}[?limit=N&pipeline=<name>]` | Tenant DLQ inspection: the total and the counts by pipeline and by reason; with `limit` (at most 100) also the entries with event, reason, attempts, last error and timestamps. Non-destructive |
| `POST /actuator/dlq/{tenantId}` | Tenant DLQ replay: each entry goes back to its pipeline as a fresh delivery (attempts and age reset); the body `{"pipeline":"<name>"}` limits it to one pipeline |
| `DELETE /actuator/dlq/{tenantId}?pipeline=<name>` | Tenant DLQ purge. **Irreversible**: it discards the entries instead of replaying them, optionally for one pipeline only. All three DLQ operations touch only that tenant's queue; use `_platform` for tenantless events |
| `GET /actuator/pipelines/{tenantId}` | Deployed pipelines with their effective retry and batch settings, and configuration warnings |
| `POST /actuator/pipelines/{tenantId}/dry-run` | Pipeline dry run: which pipelines events reach and why; fixture `cases` pass or fail |

## Metrics

Read a metric with `GET /actuator/metrics/<name>`; Prometheus gets them all from `/actuator/prometheus`.

| Metric | Meaning |
|--------|---------|
| `auditflow.consumer.events.processed` | Total events processed |
| `auditflow.consumer.events.inflight` | Events currently in flight |
| `auditflow.pipeline.outcomes` | Router: per-pipeline `ENQUEUED` and `SKIPPED` counts |
| `auditflow.pipeline.duration` | Per-pipeline processing duration |
| `auditflow.delivery.outcomes` | Delivery: delivered, deferred, retried and duplicate, per tenant and pipeline |
| `auditflow.delivery.deadlettered` | DLQ entries written, per tenant, pipeline and reason |
| `auditflow.delivery.latency` | Delay from the router enqueuing a delivery to its sink accepting it (retries included), per tenant and pipeline; fixed buckets of 1 s, 10 s, 1 min, 5 min, 15 min, 1 h and 3 h |
| `auditflow.tenant.events` | Per-tenant lifecycle outcomes (routed, delivered, quarantined, `rejected:*`) |
| `auditflow.circuitbreaker.state` | State of each circuit breaker: `0` closed, `1` open, `2` half-open |

The circuit breakers guard the calls to the transformer and sink services. They are configured with `auditflow.circuitbreaker.*` ([the settings](../delivery-model/index.md)).

## Transformer and sink endpoints

Both Python services expose the same endpoints:

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | Basic health check (UP or DOWN) |
| `GET /ready` | Readiness probe (Kubernetes) |
| `GET /live` | Liveness probe |
| `GET /info` | Service metadata |
| `GET /registry` | The available sinks or transformers, and the modules that failed to import |
| `POST /registry/reload` | Reload the modules |

## Rate limiting

Per-pipeline rate limiting is available and **off by default**. Turn it on in the backend configuration:

```yaml
auditflow:
  ratelimit:
    enabled: true
    default-limit-for-period: 1000
    default-limit-refresh-period: PT1S
```

A rate-limited delivery is deferred (back in a few seconds) without spending a retry attempt.

## Graceful shutdown

The backend tracks in-flight events and drains them when it stops, for up to 25 seconds inside Spring's 30-second shutdown phase. During the shutdown it rejects new events, so that the in-flight work can finish.
