---
title: AuditFlow development
parent: Community & Contributing
nav_order: 11
---

# AuditFlow development

How to work on the AuditFlow code: run the stack from source, try the ClickHouse sink, test a change, add a sink or a transformer, and use the local observability stack.

To configure, deploy and operate AuditFlow, start with the [AuditFlow reference](../modules/auditflow/index.md). It covers the [architecture](../modules/auditflow/index.md#architecture), the [time fields](../modules/auditflow/index.md#time-fields-event-time-and-receipt-time), the [message broker](../modules/auditflow/deployment/index.md#choose-a-message-broker) and the [health endpoints and metrics](../modules/auditflow/operations/index.md).

## Prerequisites

| Requirement | Check command |
|---|---|
| Java (Temurin) and Maven | `java --version`, `mvn --version` |
| Python | `python3 --version` |
| Docker Engine 24+ | `docker --version` |
| Docker Compose v2 | `docker compose version` |
| `just` task runner | `just --version` |
| `curl` | `curl --version` |

The Java, Maven and Python versions are the ones pinned in the workspace's [`tool-versions.env`](https://github.com/Labs64/labs64.io-workspace/blob/master/tool-versions.env), and the build fails when Java or Maven is too old. Optional but useful: `jq` to pretty-print JSON, and `gh` for pull requests.

**Credentials.** The stack runs with local-only defaults: `guest`/`guest` for RabbitMQ and `auditflow`/`auditflow` for ClickHouse. Copy `.env.example` to `.env` only if you need other values:

```bash
cp .env.example .env
```

## Project layout

```text
labs64.io-auditflow/
├── auditflow-api/           # Java client library + canonical OpenAPI spec
│   └── src/main/resources/openapi/openapi-audit-v1.yaml  # Single source of truth for API contract
├── auditflow-be/            # Java backend (Spring Boot)
│   ├── src/main/java/       # Service code
│   ├── src/test/java/       # JUnit tests
│   └── src/main/resources/
│       └── application.yml  # Main configuration (tenant source, broker, OTel endpoints)
├── auditflow-transformer/   # Python transformer service
│   ├── transformer.py       # FastAPI app
│   ├── transformers/        # Built-in transformers (zero, audit_loki, audit_opensearch, audit_clickhouse)
│   ├── transformers_bootstrap/  # Mounted at runtime for custom transformers
│   └── tests/
├── auditflow-sink/          # Python sink service
│   ├── sink.py              # FastAPI app
│   ├── sinks/               # Built-in sinks
│   ├── sinks_bootstrap/     # Mounted at runtime for custom sinks
│   └── tests/
├── tenants/                 # Tenant files (pipelines) and their fixtures
├── docker-compose.yml               # Local stack (3 services + RabbitMQ + Valkey + Cerbos + ClickHouse)
├── docker-compose-observability.yml # Observability overlay (OTel Collector + Tempo + Loki + Prometheus + Grafana)
├── docker-compose-sqs.yml           # Overlay that runs the backend on Amazon SQS (ElasticMQ)
├── examples/                        # Runnable examples, not part of any image
│   ├── load-tests.ipynb             # Load and performance testing notebook
│   └── clickhouse/                  # schema.sql (core) + seeder
├── observability/                   # Config for the observability overlay
│   ├── otel-collector/config.yaml   # OTel Collector: receivers, processors, exporters
│   ├── prometheus/prometheus.yml    # Prometheus scrape targets
│   ├── loki/loki.yaml               # Loki log storage config
│   ├── tempo/tempo.yaml             # Tempo trace storage config
│   └── grafana/                     # Grafana provisioning (datasources + dashboards)
├── justfile                         # Top-level task runner
└── .env.example                     # Local credentials template
```

## Running locally

### Docker

The default stack is the Kubernetes stack minus the gateway: the three services plus RabbitMQ, Valkey, Cerbos and ClickHouse, with the same Valkey-backed idempotency and rate limiting as the chart.

```bash
just up        # build the JAR and the images, start everything
just up obs    # start with the observability overlay
just up sqs    # run the backend on Amazon SQS (ElasticMQ) instead of RabbitMQ
just logs      # tail all service logs (Ctrl+C to stop)
just log sink  # tail one service
just status    # container health
just down      # stop the containers (keeps images)
just clean     # stop and remove the volumes (full reset)
```

`just up` prints the URLs of the stack. To publish a first event and see it arrive, follow the [Quick Start](../modules/auditflow/index.md#quick-start) of the reference; the checklist [Manual verification](#manual-verification) below goes further.

### Host-based development

Run the infrastructure in Docker and the services directly on your machine for faster iteration:

```bash
# 1. Start only RabbitMQ and Valkey
docker compose up rabbitmq redis -d

# 2. In separate terminals, run each Python service with hot reload:
cd auditflow-transformer && just run-local   # http://localhost:8081
cd auditflow-sink        && just run-local   # http://localhost:8082

# 3. Run the backend with Maven:
cd auditflow-be
mvn spring-boot:run \
  -Dspring-boot.run.jvmArguments="-Dspring.rabbitmq.host=localhost -Dspring.rabbitmq.port=5673"
```

### ClickHouse in the local stack

ClickHouse is part of the default stack so that the local setup delivers events to a **queryable** destination, not just a log line. The `clickhouse-analytics` pipeline is enabled for both the `demo` and `_platform` tenants, and `examples/clickhouse/schema.sql` (the core audit columns) is applied on first start. The sink, the transformer and the schema are described in [ClickHouse](../modules/auditflow/sinks-and-transformers/index.md#clickhouse); a use case adds its own columns on top, as described in [Modelling your own domain](../modules/auditflow/sinks-and-transformers/index.md#modelling-your-own-domain).

With the stack running:

```bash
just ch-seed                              # publish synthetic API, licensing and Payment Gateway events
just ch-seed "--events 20000 --days 90"   # a bigger stream
just ch-seed "--seed 7"                   # a reproducible one
just ch-events                            # the 20 most recent stored events
just ch-stats                             # counts by tenant, event type, API method and status
just ch "SELECT count() FROM audit_events WHERE tenant_id = 'demo'"
just ch-shell                             # interactive clickhouse-client
```

ClickHouse is also reachable at http://localhost:8123/play (`auditflow` / `auditflow`) and over the native protocol on `localhost:9000` for JDBC, ODBC and BI tools. The round trip with every column checked is under [Check the ClickHouse column contract](#check-the-clickhouse-column-contract).

Worth knowing when you work with ClickHouse in this stack:

- `tenant_id` is the **leading `ORDER BY` column**. A tenantless event stores an empty string: routing maps a null tenant to `_platform`, but the event body the transformer reads keeps its null `tenantId`. Publish with an explicit `tenantId` for representative partition pruning.
- Redaction runs in the **backend**, before the pipeline, so it is visible in the stored row. The `JAVA_OPTS` of the backend in `docker-compose.yml` mask `extra.userId` (stored as `user_id = '***'`) and drop `extra.apiKey`. They deliberately avoid keys that are promoted to reporting dimensions, because a redacted dimension makes a dashboard look empty rather than broken.
- The init scripts run only on an **empty data directory**. After you edit a schema file, run `just clean && just up`; a plain restart keeps the old table.
- **Truncating the table is not a clean slate.** `TRUNCATE TABLE audit_events` empties ClickHouse, but the backend's idempotency store (Valkey) still remembers every event ID as delivered. Republishing the same events (for example `just ch-seed` again) reports success at the HTTP layer and delivers **no** rows, because the consumer sees only duplicates. `docker compose exec redis sh -c 'valkey-cli -a "$REDIS_PASSWORD" --no-auth-warning FLUSHALL'` clears that state; `just clean && just up` does both at once.

## Manual verification

A checklist for confirming that a build works end to end, before you sign off on a change or as a first pass if you are new to the repository. Each step is one action and one expected result. It takes about ten minutes and assumes nothing is running yet. It is the manual counterpart to [Testing](#testing): the automated suites check units and single endpoints, this checklist drives the running stack through the paths an integrator or auditor cares about: delivery, tenant isolation, redaction and the dead-letter queue.

**1. Start clean**

```bash
just clean   # only if a previous stack is still around; it also removes the volumes
just up
just status  # repeat until every row shows "healthy"
```

Expect every container (`backend`, `transformer`, `sink`, `rabbitmq`, `redis`, `cerbos`, `clickhouse`) to show `Up ... (healthy)`.

**2. Publish a plain event and confirm delivery**

```bash
curl -s -X POST http://localhost:8080/audit/publish \
  -H "Content-Type: application/json" \
  -d '{"eventType":"user.login","sourceSystem":"smoke-test","tenantId":"demo"}'
```

Expect the response body `Audit event published successfully`. Then:

```bash
just log sink   # Ctrl+C once you see it
```

Expect a `POST /sink/logging_sink HTTP/1.1" 200 OK` log line carrying the event you just sent.

**3. Confirm a duplicate is delivered once**

Publish the same `eventId` twice:

```bash
ID=$(uuidgen)
for i in 1 2; do
  curl -s -X POST http://localhost:8080/audit/publish \
    -H "Content-Type: application/json" \
    -d '{"eventId":"'$ID'","eventType":"order.created","sourceSystem":"smoke-test","tenantId":"demo"}'; echo
done
sleep 4
docker compose logs sink | grep -c "$ID"
```

Both calls answer `200`, because the API accepts the message each time, but the command prints `1`: the idempotency store (Redis in the local stack) drops the second copy before delivery, so the logging sink received the event once.

**4. Confirm tenant isolation**

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:8080/audit/publish \
  -H "Content-Type: application/json" \
  -d '{"eventType":"user.login","sourceSystem":"smoke-test","tenantId":"does-not-exist"}'
```

Expect `403`: an unprovisioned tenant is rejected at ingest and never silently routed to another tenant's sink. The tenant model is in [Configuring pipelines](../modules/auditflow/configuring-pipelines/index.md).

**5. Confirm redaction and the ClickHouse round trip**

```bash
curl -s -X POST http://localhost:8080/audit/publish \
  -H "Content-Type: application/json" \
  -d '{"eventType":"payment.succeeded","sourceSystem":"smoke-test","tenantId":"demo",
       "extra":{"userId":"alice","apiKey":"super-secret","durationMs":12}}'

just ch "SELECT user_id, duration_ms, has(extra,'apiKey') AS has_api_key
         FROM audit_events ORDER BY event_time DESC LIMIT 1"
```

Expect `user_id = '***'` (masked), `has_api_key = 0` (dropped before the pipeline saw it) and `duration_ms` intact. This confirms that redaction runs in the backend, before the broker, and leaves reporting dimensions alone: see the redaction rules in the backend `JAVA_OPTS` of `docker-compose.yml`. For every column of the contract, see [Check the ClickHouse column contract](#check-the-clickhouse-column-contract).

**6. Confirm the DLQ is reachable and empty on a healthy run**

```bash
curl -s http://localhost:8080/actuator/dlq/demo
```

Expect `"messageCount":0` and `"status":"available"` in the answer: no messages are waiting after the steps above. To exercise a failure (inspect, replay, purge), see [Dead Letter Queue filling up](../modules/auditflow/troubleshooting/index.md#dead-letter-queue-filling-up), which points a pipeline at an unreachable destination and recovers from it.

**7. Tear down**

```bash
just down     # keeps the images; `just clean` also removes the volumes
```

If every step matched its expected result, the core paths (ingest, routing, idempotency, tenant isolation, redaction, delivery and the DLQ safety net) work.

### Check the ClickHouse column contract

Step 5 checks two columns. This is the whole contract between the transformer, the sink and `examples/clickhouse/schema.sql`: the output keys of `audit_clickhouse` are exactly the insertable column names. Publish an event that uses every promoted key, a geolocation and one key that is not promoted:

```bash
ID=$(uuidgen); ORDER="ORD-$(date +%s)"; ET=$(date -u +%Y-%m-%dT%H:%M:%SZ)
curl -s -X POST http://localhost:8080/audit/publish -H "Content-Type: application/json" -d '{
  "eventId": "'$ID'", "eventTime": "'$ET'", "correlationId": "REQ-'$ORDER'",
  "eventType": "api.call", "sourceSystem": "payment-gateway", "tenantId": "demo",
  "geolocation": {"lat": 48.1264019, "lon": 11.5407647, "countryCode": "DE",
                  "country": "Germany", "region": "Bavaria", "city": "Munich"},
  "extra": {"actionStatus": "SUCCESS", "actionMessage": "round trip", "userId": "customer123",
            "durationMs": 128, "actionName": "payments.pay", "responseStatus": 200,
            "paymentMethod": "stripe", "orderId": "'$ORDER'", "apiKey": "super-secret-key"}}'
```

The write is asynchronous, and a `200` from the sink means the row is durably written (`async_insert` with `wait_for_async_insert=1`). Poll until the row is there, then read it back:

```bash
until [ "$(just ch "SELECT count() FROM audit_events WHERE event_id = toUUID('$ID')")" != "0" ]; do sleep 1; done
just ch "SELECT * FROM audit_events WHERE event_id = toUUID('$ID') FORMAT Vertical"
```

Each column below is one guarantee of the contract:

| Column or expression | Expected | What it proves |
|---|---|---|
| `event_type`, `source_system` | `api.call`, `payment-gateway` | Field mapping |
| `tenant_id` | `demo` | The leading `ORDER BY` column carries the tenant |
| `correlation_id` | `REQ-<order>` | Request tracing |
| `formatDateTime(event_time, '%Y-%m-%dT%H:%i:%SZ')` | the `eventTime` you sent | `event_time` is the event time, not the receipt time |
| `action_name`, `action_status` | `payments.pay`, `SUCCESS` | Promotion out of `extra` |
| `response_status`, `duration_ms` | `200`, `128` | Typed `UInt16` and `UInt32` columns |
| `geo_city`, `round(geo_lat, 4)` | `Munich`, `48.1264` | Geolocation is flattened into columns |
| `extra['paymentMethod']`, `extra['orderId']` | `stripe`, the order | A key that is not promoted stays in the `Map` column, never dropped |
| `user_id` | `***` | Redaction (mask) in the backend, before the pipeline |
| `has(extra, 'apiKey')` | `0` | Redaction (drop) in the backend, before the pipeline |

The demo configuration redacts `extra.userId` and `extra.apiKey` and leaves `durationMs` and `actionStatus` alone: those keys are promoted to reporting dimensions, and a redacted dimension makes a dashboard look empty rather than broken.

### Query the stored events

Aggregations are what ClickHouse adds over a log line. These are the shapes an audit dashboard is built from; fill the table with `just ch-seed` first:

```bash
just ch "SELECT tenant_id, action_name, action_status, count() AS events,
                min(event_time) AS first_seen, max(event_time) AS last_seen
         FROM audit_events GROUP BY tenant_id, action_name, action_status
         ORDER BY events DESC LIMIT 10"

just ch "SELECT action_name, count() AS calls, countIf(action_status = 'FAILURE') AS failures,
                round(100 * failures / calls, 2) AS failure_pct,
                round(quantile(0.95)(duration_ms)) AS p95_ms
         FROM audit_events WHERE action_name != ''
         GROUP BY action_name ORDER BY calls DESC LIMIT 10"
```

Group on `event_time`, not on `timestamp`, which is the receipt time ([Time fields](../modules/auditflow/index.md#time-fields-event-time-and-receipt-time)). Publish an explicit `tenantId` too: a tenantless event stores an empty `tenant_id`, which defeats the partition pruning the key suggests.

### Look at the running system

```bash
curl -s http://localhost:8080/actuator/metrics/auditflow.consumer.events.processed   # events the consumer has processed
curl -s -u guest:guest http://localhost:15673/api/queues/%2F/labs64-audit-topic.labs64.io-auditflow   # "messages_ready" is 0 when everything is consumed
curl -s http://localhost:8081/registry    # transformer modules, and the ones that failed to import
curl -s http://localhost:8082/registry    # sink modules
```

## Testing

```bash
just test      # API client, backend, transformer, sink and end-to-end tests
```

### Backend (Java)

```bash
just test-be
# or directly:
mvn -B verify -pl auditflow-be -am
```

The tests live in `auditflow-be/src/test/java/` and use JUnit, Spring Boot Test and Mockito. Key test classes:

- `AuditServiceTest`: the router: matching pipelines, idempotency, quarantine, confirmed enqueue
- `PipelineExecutorTest`: the transformer chain, sink and fallback, poison, retryable and throttled outcomes, batches
- `DeliveryWorkerTest`: delivered, deferred, retried and dead-lettered deliveries, retry policy, batch grouping, acknowledgements
- `ConfirmingPublisherTest` and `RetryPolicyTest`: publisher confirms, delay tiers and limits
- `ConditionEvaluatorTest` and `ConditionEvaluatorExtensionsTest`: all condition operators, `cidr` and `wildcard`, nested groups, explanations
- `PipelineDryRunTest` and `PipelinesEndpointTest`: the dry run, fixture cases, warnings and the admin endpoint
- `TenantFixturesTest`: every repository tenant in `tenants/` against its `tenants/fixtures/<tenant>.yaml`
- `DlqEndpointTest`: DLQ counts, inspection with entries, replay and purge
- `SinkServiceTest` and `TransformationServiceTest`: the HTTP calls, circuit breaker and retry
- `DeliveryErrorsTest`: error classification (poison or retryable)
- `RedisIdempotencyServiceTest` and `InMemoryIdempotencyServiceTest`: the deduplication stores

The repository tenants in `tenants/` are checked by `TenantFixturesTest` on every build. Deployments keep their own fixtures next to their tenant files and check them the same way ([Pipeline dry run and tenant fixtures](../modules/auditflow/configuring-pipelines/index.md#pipeline-dry-run-and-tenant-fixtures)).

### Python services

```bash
just test-transformer
just test-sink
# or from each directory:
cd auditflow-transformer && python3 -m pytest -v
cd auditflow-sink        && python3 -m pytest -v
```

The tests use `pytest` and `httpx` (TestClient). They cover the plugin registry, endpoint routing and error handling, and they enforce the [rules for new modules](#rules-every-module-follows) on every module in `transformers/` and `sinks/`.

### End to end

The end-to-end suites live in each module's `tests/e2e/` and in [`labs64.io-tests`](./regression-tests.md); `just test-e2e` runs the AuditFlow ones. They need the stack running. To watch a delivery by hand, run `just log sink` and look for `Audit Event Logged`.

### Load-test notebook

`examples/load-tests.ipynb` is a configurable load and performance notebook with named profiles: `slow_stream`, `fast_heavy`, `sustained_moderate`, `ramp_saturation`, `spike`, `soak`, `payload_variable` and `count_exact`. Install the prerequisites with `pip install jupyter requests`, start the stack and open it:

```bash
just up
just notebook-load-test
```

Run the setup sections once per session, set `ACTIVE_PROFILE`, then run the test section for each run. Charts appear after every run, and `compare_runs()` compares them.

## Adding a sink or a transformer

The runtime side (drop a `.py` file in `sinks/` or `transformers/`, reference it by name, no backend change) is in [Adding your own sink or transformer](../modules/auditflow/sinks-and-transformers/index.md#adding-your-own-sink-or-transformer). When you add a built-in module to the repository:

1. Create `auditflow-sink/sinks/my_sink.py` implementing `process(event_data: dict, properties: dict) -> dict`, or `auditflow-transformer/transformers/my_transformer.py` implementing `transform(input_data: dict) -> dict`. A sink whose destination takes many records per request can also define `process_batch(events: list, properties: dict) -> list`, which pipelines with `batch.enabled` use ([Writing a batch in one call](../modules/auditflow/sinks-and-transformers/index.md#writing-a-batch-in-one-call-optional)). At runtime, put custom modules in `sinks_bootstrap/` or `transformers_bootstrap/` instead.
2. If the module needs new Python packages, add them to `requirements.txt` of that service.
3. Reference it from a tenant's pipeline by file name without `.py` ([Configuring pipelines](../modules/auditflow/configuring-pipelines/index.md)), for example:

```yaml
# tenants/_platform.yaml (or tenants/<tenantId>.yaml)
tenantId: _platform
enabled: true
pipelines:
  - name: my-pipeline
    enabled: true
    transformer:
      name: my_transformer
    sink:
      name: my_sink
      properties:
        api-key: "${secretRef:apiKey}"   # resolved from the tenant's own secret store
```

Chains of transformers and pipeline steps are described in [Pipeline steps and the step context](../modules/auditflow/configuring-pipelines/index.md#pipeline-steps-and-the-step-context).

### Rules every module follows

`extra` is an open map. The rules (open, absent is absent, nothing is dropped, uniform extension) are listed in [Event fields](../modules/auditflow/index.md#event-fields); this is how they are enforced in the code:

- `auditflow-transformer/tests/test_extra_contract.py` checks them across every module in `transformers/`, so a new transformer is covered on arrival. A promoting transformer exposes `make_transform(extra_promoted=None, module_id=None)` and `transform.promoted`.
- On the sink side there is no single contract test for all modules. `auditflow-sink/tests/test_syslog_sink.py` exercises the rules for one sink: a sink must not require an `extra` key, must not invent a placeholder such as `"unknown"` or `"N/A"` for a missing one, and must deliver every non-promoted key through whatever metadata channel its destination offers (a map column, structured-log fields, a CEF extension).
- Promotion belongs to the transformer. A sink has no equivalent: it receives what the transformer produced and does not promote keys itself.
- A **domain** module may require its own keys (`netlicensing_sink` needs `extra.transaction`), provided it documents them and gates on `eventType` first.
- Never read `timestamp` or `eventTime` directly and never read the clock to stamp an entry. Use `auditflow_sdk.event_time(event)` for "the time of this entry" and, in a sink, `received_at(event)` for the storage layout (the transformer SDK has the same two names and returns the ISO string). `tests/test_time_fields.py` in both services enforces this for every module. A destination that stamps its own arrival time (a `DEFAULT now()` column) says so in the column's name (`inserted_at`).

### Message broker adapters

The code outside `auditflow-be/.../broker/` knows only the port `MessageBroker`. Each broker is an adapter package with its own consumers: `broker/rabbit/` and `broker/sqs/`. `auditflow.broker.type` (`AUDITFLOW_BROKER_TYPE`) picks one. How a deployment sets up its queues, IAM policy and Helm values is in [Choose a message broker](../modules/auditflow/deployment/index.md#choose-a-message-broker). What differs inside:

| | RabbitMQ | SQS |
|---|---|---|
| Topology | Declared on startup (`RabbitTopology`) | `<prefix>ingest`, `-ingest-dlq`, `-delivery`, `-quarantine`, `-dlq-<tenant>`; missing ones are created when `create-queues` is set |
| Confirm | Publisher confirm and mandatory return | `SendMessageBatch` result per entry |
| Delays | One TTL queue per tier | Per-message `DelaySeconds`; over 15 minutes a `not-before` header and 15-minute hops |
| Headers | AMQP headers | One JSON message attribute (`x-auditflow-headers`), because SQS allows 10 attributes |
| DLQ scan | `basic.get` and nack | Receive with a visibility timeout, then delete or release |

Try the SQS adapter with `just up sqs`: the backend runs against ElasticMQ (`docker-compose-sqs.yml`, `localhost:9324`) and creates its queues on first use:

```bash
aws --endpoint-url http://localhost:9324 --region eu-west-1 sqs list-queues
```

A new broker is a new adapter: implement `MessageBroker` (publish with a durable confirm, tenant DLQ creation, a non-destructive scan), feed `IngestConsumer.consume` and `DeliveryWorker.process` from its consumers, and put both behind `@ConditionalOnProperty(name = "auditflow.broker.type", havingValue = "<type>")`.

## The local observability stack

`just up obs` adds five containers to the base stack:

| Component | URL | Credentials | Purpose |
|-----------|-----|-------------|---------|
| Grafana | http://localhost:3000 | admin / admin | Dashboards (pre-provisioned) |
| Prometheus | http://localhost:9090 | none | Metrics query UI |
| Tempo | http://localhost:3200 | none | Trace storage (API only; use Grafana) |
| Loki | http://localhost:3100 | none | Log storage (API only; use Grafana) |
| OTel Collector | localhost:4317 / 4318 | none | OTLP receiver (gRPC / HTTP) |

The model behind it (instrumentation injected by the deployment, never built into a service) is described in [Observability](./observability.md). In this stack:

```text
Backend (Java)                 Python services
    │  traces, logs → OTLP/HTTP    │  traces, logs, metrics → OTLP/HTTP
    │  (OTel Java agent)           │
    │  metrics → /actuator/prometheus (scraped)
    └──────────────┬───────────────┘
                   ▼
         OTel Collector (:4318 HTTP, :4317 gRPC)
           │   │   │
           │   │   └─► Prometheus exporter (:8889) ◄── Prometheus scrapes
           │   └─────► Loki (:3100, OTLP)                (logs)
           └─────────► Tempo (:3200)                     (traces)

Prometheus (:9090)
  ├── scrapes backend:8080/actuator/prometheus
  └── scrapes otel-collector:8889  (metrics from the Python services and span metrics)

Grafana (:3000)
  ├── datasource: Prometheus → http://prometheus:9090
  ├── datasource: Loki       → http://loki:3100
  └── datasource: Tempo      → http://tempo:3200
```

**The Java backend.** The overlay sets `JAVA_TOOL_OPTIONS=-javaagent:/otel/opentelemetry-javaagent.jar`, which activates the agent bundled in the image; without the overlay the JVM runs agent-free. The agent exports traces and logs over OTLP/HTTP to the collector (`OTEL_EXPORTER_OTLP_ENDPOINT`). Metrics stay on Micrometer: `OTEL_METRICS_EXPORTER=none`, and Prometheus scrapes `/actuator/prometheus` (job `auditflow-backend`), so the dashboard's metric names stay stable.

**The Python services.** The overlay sets `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318` and `OTEL_LOGS_EXPORTER=otlp`, `OTEL_METRICS_EXPORTER=otlp` on the transformer and the sink. Their metrics reach Prometheus through the collector's Prometheus exporter (port 8889).

**The collector** (`observability/otel-collector/config.yaml`) drops probe traffic (health and metrics paths) from the traces before they reach Tempo, forwards traces to Tempo and logs to Loki, derives request-rate, error and duration metrics from the spans, and exposes all metrics for Prometheus on port 8889.

**The dashboard.** *AuditFlow — Overview* (`observability/grafana/dashboards/auditflow-overview.json`) is loaded automatically. It shows the status (submit rate, pipeline success, dead-lettered deliveries, queue depth), the totals and the event flow, the request rate and latency of the backend, the transformer and the sink, the JVM heap, CPU and threads, the logs of failed processes, and the per-tenant event flow and rejections. The datasource UIDs are fixed (`prometheus`, `loki`, `tempo`) so that cross-signal links work: a trace in Tempo opens its correlated logs in Loki.

**Verify that it works.**

```bash
# 1. The collector received data (metrics exposed on port 8889)
curl -s http://localhost:8889/metrics | grep auditflow | head -5

# 2. Prometheus has its targets up
curl -s http://localhost:9090/api/v1/targets | python3 -m json.tool | grep '"health"'

# 3. Loki received logs
curl -s 'http://localhost:3100/loki/api/v1/query?query={service_name=~"auditflow.*"}' | python3 -m json.tool

# 4. Tempo received traces (after you have published at least one event)
curl -s http://localhost:3200/api/search | python3 -m json.tool | head -20
```

`just up obs` stops a running stack before it starts, so you do not need `just down` first. Give the containers about a minute to become healthy (`docker compose ps`).

**No data in Grafana or Prometheus.**

1. **Check the collector first.** All other problems are secondary if it is down:

   ```bash
   docker ps --filter name=auditflow-otel-collector --format '{% raw %}{{.Status}}{% endraw %}'
   docker logs auditflow-otel-collector 2>&1 | tail -20
   ```

   If it exited with a configuration error, validate `observability/otel-collector/config.yaml` against the pinned image (the command is in the file's header).
2. **Prometheus targets not up.** Open http://localhost:9090/targets and look for `backend:8080` and `otel-collector:8889`. If `backend` is down, the application may still be starting: wait about 30 seconds and refresh.
3. **No logs in Loki.** Publish at least one event, then query Loki again; the backend sends logs through the agent once it is running.
4. **No traces in Tempo.** Publish an event and check Grafana ▸ Explore ▸ Tempo ▸ Search. Health and metrics requests are dropped on purpose.
5. **Pipeline errors in the collector:** `docker logs auditflow-otel-collector 2>&1 | grep -i error`.

## Troubleshooting

**Python service hot reload does not work.** `just run-local` starts Uvicorn with `--reload`, which watches the current directory. Edit the files in the service directory, not inside the container.

**The Maven build fails with "Java version not supported".** The `maven-enforcer-plugin` fails the build when Java or Maven is older than the pinned versions. Check `java --version` and `mvn --version` against [`tool-versions.env`](https://github.com/Labs64/labs64.io-workspace/blob/master/tool-versions.env).

For problems with a running AuditFlow (events not consumed, a sink answering 422 or 500, a full dead-letter queue), see the [AuditFlow troubleshooting](../modules/auditflow/troubleshooting/index.md) page.

## Quick reference

### Service URLs

| URL | Purpose |
|---|---|
| http://localhost:8080/swagger-ui.html | Interactive API: publish events from the browser |
| http://localhost:8080/actuator/health | Backend liveness and readiness |
| http://localhost:8080/actuator/metrics | Metrics (filter with `?name=auditflow.*`) |
| http://localhost:8080/actuator/prometheus | Prometheus scrape endpoint |
| http://localhost:8080/actuator/dlq/{tenantId} | DLQ management |
| http://localhost:8081/docs | Transformer API documentation and transformer list |
| http://localhost:8082/docs | Sink API documentation and sink list |
| http://localhost:15673 | RabbitMQ management UI (guest / guest) |
| http://localhost:8123/play | ClickHouse query UI (auditflow / auditflow) |

### Observability URLs (with `just up obs`)

| URL | Purpose |
|---|---|
| http://localhost:3000 | Grafana dashboards (admin / admin) |
| http://localhost:9090 | Prometheus query UI |
| http://localhost:3100 | Loki API (use Grafana for the UI) |
| http://localhost:3200 | Tempo API (use Grafana for the UI) |
| http://localhost:8889/metrics | OTel Collector Prometheus exporter |
