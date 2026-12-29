---
name: otel-collector
description: OpenTelemetry Collector component configuration. Use when authoring, reviewing, or debugging Collector YAML for a specific receiver, processor, exporter, connector, or extension — config keys, defaults, validation rules, signal support, stability levels, and component-level gotchas. Triggers on Collector component questions including receivers, processors, exporters, connectors, extensions, component renames, signal support, and pipeline wiring; failover, fallback, or backup exporters and failing back to the primary; the ClickHouse exporter, `async_insert`, and `create_schema`; exporting or archiving telemetry to S3 or object storage; replaying or backfilling from S3; S3 event notifications via SQS; and `awss3` or `aws_s3`.
---

# OpenTelemetry Collector

This skill covers the configuration surface of individual OpenTelemetry Collector components. It targets [opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) and [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib).

It does **not** cover OTTL expressions (see `otel-ottl`), declarative SDK configuration (`otel-declarative-config`), deploying the eBPF profiler or other profiles producers (`otel-profiles`), or end-to-end pipeline design choices. Reach for those skills when the question is about transformation language, SDK setup, or pipeline composition.

## Workflow

1. **Identify the component.** Find the `type` in the user's config or question (`log_dedup`, `interval`, `otlp`, …). Note that many components have been renamed to snake_case since v0.146.0 with deprecated aliases preserved — see [Recent renames](#recent-renames).
2. **Load the component page before answering.** If the component is in the [Component index](#component-index), always read the `README.md` path in its index row first — the top-level index is only a routing aid, not enough evidence for an answer. Follow its **Details** index to the smallest relevant file: read `configuration.md` for versioned keys, defaults, or validation; `quirks.md` for stability, availability, failure behavior, or migration traps; and the other detail files only as the question requires. Do not infer exact configuration or status from the summary row or memory.
3. **If the component is not indexed**, say so explicitly and fall back to the upstream README under `processor/<name>/`, `receiver/<name>/`, `exporter/<name>/`, `connector/<name>/`, or `extension/<name>/` in [opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib). Don't invent config keys from memory — Collector components evolve quickly.
4. **Apply Collector-wide conventions.** Named instances (`type/name`), stability levels, and pipeline placement rules in [Collector-wide conventions](#collector-wide-conventions) apply to every component.
5. **Verify.** Run the component page's **Verification** recipe — `telemetrygen` (see the `otel-telemetrygen` skill) plus a `debug` or `file` exporter — to confirm the component behaves as the docs claim. Alpha- and Development-stability components are common here, and behavior changes between releases. See [Verification harness](#verification-harness) for how to run a recipe end-to-end.

## Component index

Each component is a directory under `components/<type>/`. The `File` column points at the lean `README.md` (metadata, description, main use-cases, and a **Details** index); the full config reference, verification recipe, advanced use-cases, and quirks live in on-demand detail files linked from that README.

Coverage is intentionally selective. If a component is not indexed here, fall back to the upstream component README for the user's Collector version.

Stability cells come from core `v0.165.0` and contrib `v0.165.1`; [references/release-sources.md](references/release-sources.md) names the release and changelog behind the stability cells and the v0.164.0 to v0.167.0 notes. Values hold for the named releases; check the current release before relying on them.

Rename and "since" versions name the first tag whose `metadata.yaml` carries the change.

| Type | File | Kind | Signals | Stability | Summary |
|------|------|------|---------|-----------|---------|
| `log_dedup` | `components/log_dedup/README.md` | processor | logs | Alpha | Deduplicates identical log records over a time window into one record with a count. Renamed from `logdedup` in v0.151.0. |
| `interval` | `components/interval/README.md` | processor | metrics | Alpha | Buffers metrics and emits one point per series per interval; non-monotonic sums pass through unchanged. |
| `tail_sampling` | `components/tail_sampling/README.md` | processor | traces | Beta | Buffers whole traces and keeps or drops each one by policy after a wait window. |
| `drain` | `components/drain/README.md` | processor | logs | Alpha | Clusters log bodies and annotates each record with a template. |
| `redaction` | `components/redaction/README.md` | processor | traces, logs, metrics | Beta (traces), Alpha (logs/metrics) | Masks or removes sensitive attribute keys and values by allow/block list. |
| `filter` | `components/filter/README.md` | processor | traces, metrics, logs, profiles | Alpha (traces/metrics/logs), Development (profiles) | Drops spans, data points, log records, and profiles that match OTTL conditions. |
| `transform` | `components/transform/README.md` | processor | traces, metrics, logs, profiles | Beta (traces/metrics/logs), Development (profiles) | Mutates telemetry in place with OTTL statements (language in `otel-ottl`). |
| `probabilistic_sampler` | `components/probabilistic_sampler/README.md` | processor | traces, logs | Beta (traces), Alpha (logs) | Stateless head sampling of a percentage of traces/logs by trace ID or attribute hash. |
| `attributes` | `components/attributes/README.md` | processor | traces, metrics, logs | Beta | Edits span/log/datapoint attributes with an ordered action list and include/exclude matching. |
| `resource` | `components/resource/README.md` | processor | traces, metrics, logs, profiles | Beta (traces/metrics/logs), Development (profiles) | Edits resource attributes with the `attributes` action grammar. |
| `k8s_attributes` | `components/k8s_attributes/README.md` | processor | traces, metrics, logs, profiles | Stable (traces/metrics/logs, since v0.161), Development (profiles) | Adds Kubernetes pod, namespace, node, and workload metadata, matched to a pod by IP or resource attribute. |
| `routing` | `components/routing/README.md` | connector | traces, metrics, logs | Alpha | Routes telemetry to different pipelines by OTTL conditions, with `default_pipelines` as fallback. |
| `memory_limiter` | `components/memory_limiter/README.md` | processor | traces, metrics, logs, profiles | Beta (traces/metrics/logs), Alpha (profiles) | Refuses data with backpressure when the Go heap passes a soft/hard limit. |
| `load_balancing` | `components/load_balancing/README.md` | exporter | traces, logs, metrics | Beta (traces/logs), Alpha (metrics) | Spreads telemetry across downstream Collectors on a consistent-hash ring (e.g. by trace ID) to scale `tail_sampling`. Renamed from `loadbalancing` in v0.153.0. |
| `otlp` (receiver) | `components/otlp/README.md` | receiver | traces, metrics, logs, profiles | Stable (traces/metrics/logs), Alpha (profiles) | OTLP ingress over gRPC (`4317`) and HTTP (`4318`); default endpoint is `localhost`. |
| `otlp_grpc` (exporter) | `components/otlp_exporter/README.md` | exporter | traces, metrics, logs, profiles | Stable (traces/metrics/logs), Alpha (profiles) | Sends OTLP over gRPC with queue and retry on by default. Renamed from `otlp` in core v1.50.0. |
| `file_log` (receiver) | `components/file_log/README.md` | receiver | logs | Beta | Tails log files and parses each entry with a stanza `operators` pipeline. |
| `resource_detection` | `components/resource_detection/README.md` | processor | traces, metrics, logs, profiles | Beta (traces/metrics/logs), Development (profiles) | Detects resource attributes with an ordered `detectors` list. Renamed from `resourcedetection` in v0.153.0. |
| `file_storage` | `components/file_storage/README.md` | extension | — (not pipeline-scoped) | Beta | Persists component state to local disk (bbolt); referenced by receivers, exporter queues, and processors, not placed in a pipeline. |
| `prometheus` (receiver) | `components/prometheus/README.md` | receiver | metrics | Beta | Scrapes Prometheus endpoints with a `prometheus.yml`-style `config:` block. |
| `prometheus` (exporter) | `components/prometheus_exporter/README.md` | exporter | metrics | Beta | Exposes pipeline metrics on an HTTP endpoint for Prometheus to scrape. |
| `prometheus_remote_write` (exporter) | `components/prometheus_remote_write/README.md` | exporter | metrics | Beta | Pushes metrics as Prometheus Remote Write; uses `remote_write_queue`, not `sending_queue`. |
| `failover` | `components/failover/README.md` | connector | traces, metrics, logs | Alpha | Sends telemetry to the first healthy `priority_levels` entry and fails back after `retry_interval`. |
| `clickhouse` | `components/clickhouse/README.md` | exporter | traces, logs, metrics, profiles | Beta (traces/logs), Alpha (metrics), Development (profiles) | Inserts telemetry into ClickHouse tables over the native or HTTP protocol. |
| `awss3` (exporter) | `components/aws_s3_exporter/README.md` | exporter | traces, metrics, logs | Alpha | Writes each export request as one S3 object under a partition key. |
| `aws_s3` (receiver) | `components/aws_s3/README.md` | receiver | traces, metrics, logs | Alpha | Reads S3 objects into a pipeline, either as a one-shot time-range replay of `awss3` exporter partitions or driven by SQS `ObjectCreated` notifications. Renamed from `awss3` in v0.162.0; alias preserved. |

## Collector-wide conventions

### Named instances

Every component type supports the `type/name` pattern so the same type can be configured more than once. The pipeline references the named form:

```yaml
processors:
  log_dedup/health-checks:
    interval: 30s
    conditions:
      - 'log.attributes["log.type"] == "health_check"'
  log_dedup/access-logs:
    interval: 10s

service:
  pipelines:
    logs/health:
      processors: [log_dedup/health-checks]
    logs/access:
      processors: [log_dedup/access-logs]
```

The Collector builds a receiver or exporter once per ID and pipeline signal (core v0.165.0 [`graph.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.165.0/service/internal/graph/graph.go)), and pipelines of one signal share it. Different signals share one instance only when the factory caches it, typically through `sharedcomponent` as the `otlp` receiver does; otherwise one ID in a `traces` and a `logs` pipeline runs twice.

### Stability levels

Components publish a stability level per signal. Treat these as load-bearing when recommending production use:

| Level | Use in |
|-------|--------|
| Development | Tests and prototypes only — breaking changes expected. |
| Alpha | Limited, non-critical workloads — config keys can still change. |
| Beta | Production viable — breaking changes rare. |
| Stable | Production — backward compatibility guaranteed. |

Stability varies per component — and per signal for multi-signal components (e.g. `redaction` is Beta for traces but Alpha for logs/metrics). Don't assume a single level for the indexed set: check each component's README header metadata table for the authoritative stability and surface it when the user asks about production readiness.

### Recent renames

Many components have been renamed to snake_case since v0.146.0, and renames are still landing (e.g. the `awss3` receiver → `aws_s3` in v0.162.0, `sqlserver` → `sql_server` in v0.163.0; receivers and exporters of one family rename separately, so check the component's `metadata.yaml` `type`; the [`awss3` exporter](components/aws_s3_exporter/README.md) keeps its name). The legacy names remain as deprecated aliases — old configs keep working, and the configured name stays the component ID in the component's own telemetry (core v0.165.0 [`builders.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.165.0/service/internal/builders/builders.go) only logs a deprecation warning), but new configs should use the new names. Check the upstream component README for the exact rename version before flagging a config as broken.

Examples: `logdedup` → `log_dedup`, `hostmetrics` → `host_metrics`, `spanmetrics` → `span_metrics`, `servicegraph` → `service_graph`, `k8sattributes` → `k8s_attributes`, plus several `_log` and `_check` receivers.

### Exporter queue, retry, and timeout

Exporters built on core's `exporterhelper` share `sending_queue`, `retry_on_failure`, and `timeout`. [references/exporterhelper.md](references/exporterhelper.md) holds their keys, the helper's defaults, validation, and how in-memory and persistent (`storage`) queues behave; each exporter's own defaults are on its component page.

### Pipeline placement

Rules of thumb that apply across components:

- `memory_limiter` belongs first in any processor list, before anything that allocates buffers (`log_dedup`, `transform`, `tail_sampling`, …).
- Exporter-side batching (`sending_queue.batch`) is opt-in for exporters that keep the helper default, such as `otlp_grpc` ([how to enable it](references/exporterhelper.md#sending_queuebatch)). Core v0.167.0 deprecates the separate `batch` processor ([changelog](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.167.0/CHANGELOG.md)); existing pipelines still run and log a migration warning. Prefer exporter `sending_queue.batch`, or the `queue_batch` processor when batching must happen at pipeline level; place either after data-dropping processors. Since core v0.165.0 the Collector warns at startup when one pipeline has both: `Pipeline has both a batch processor and an exporter with batching enabled; this will cause double batching`. The check does not follow data through connectors.
- The `batch` processor returns `nil` once it holds the data, so export errors never reach the components in front of it (core v0.165.0 [`batch_processor.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.165.0/processor/batchprocessor/batch_processor.go)); the same holds for an exporter's [sending queue](references/exporterhelper.md#what-the-caller-sees) unless it sets `wait_for_result: true`. Data it holds in memory is lost on a crash; an exporter persistent queue ([`storage`](references/exporterhelper.md#persistent-queue-storage)) protects only data that has reached it.

### Feature gates

A Stable gate cannot be disabled (`is stable, can not be disabled`), and naming a removed gate in `--feature-gates` fails startup with `no such feature gate`. Component pages give only each gate's stage and the version it changed.

### Verification harness

Each component page's **Verification** section gives a config, a `telemetrygen` command, and the expected output. To run any of them:

1. Save the YAML to a file and start a collector that bundles the component — for components in the `contrib`/`k8s` distributions, `otelcol-contrib --config <file>.yaml`; for components not in any distribution, build a custom collector with the [OpenTelemetry Collector Builder (OCB)](https://github.com/open-telemetry/opentelemetry-collector/tree/main/cmd/builder) first.
2. Send telemetry with `telemetrygen` (see the `otel-telemetrygen` skill).
3. Watch the `debug` exporter's stdout (or the `file` exporter's output) for the expected result.

The Verification configs are **minimal repros**: they omit `memory_limiter` and other production scaffolding on purpose, to isolate the component under test. Don't copy them verbatim into production.

The `failover`, `clickhouse`, `awss3` exporter, and `aws_s3` recipes ran on `otel/opentelemetry-collector-contrib:0.165.0`, because no 0.165.1 image is published ([`otel-telemetrygen` preconditions](../otel-telemetrygen/references/collector-verification.md#preconditions)); those components differ between contrib v0.165.0 and v0.165.1 at most in `go.mod`. "Observed" in their pages marks behavior seen in that setup. Core v0.165.0 samples the Collector's own logs by default (per message, the first 10 entries every 10s, then every 100th), so a recipe that counts more log lines than that needs `service.telemetry.logs.sampling.enabled: false`.

## Adding a new component to this skill

Follow [references/adding-components.md](references/adding-components.md).
