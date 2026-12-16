# Python OpenTelemetry Breaking Changes — Audit Workflow

Use this reference when upgrading existing Python OpenTelemetry code. It teaches how to find
deprecated or renamed APIs from upstream CHANGELOGs rather than embedding a static list that
rots with each release.

## Step 1: Fetch the CHANGELOGs

Fetch both released upstream sources before reviewing any code. This file covers releases
through core **1.45.2** and contrib **0.66b2**:

```
WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-python/v1.45.2/CHANGELOG.md
WebFetch https://raw.githubusercontent.com/open-telemetry/opentelemetry-python-contrib/v0.66b2/CHANGELOG.md
```

Scan for entries marked **Deprecated**, **Removed**, or **Breaking** in the version range you are
crossing. Contrib and SDK carry independent version numbers but are released in lock-step (see
Step 2); check both even for SDK-only upgrades, because contrib instrumentation libraries depend
on the SDK ABI.

## Step 2: Understand the Dual Versioning Scheme

Python OpenTelemetry uses two independent version tracks:

| Track | Packages | Example |
|---|---|---|
| Stable (SemVer 1.x) | `opentelemetry-api`, `opentelemetry-sdk` | `1.45.0` |
| Beta (`0.Yb`-suffix) | `opentelemetry-instrumentation-*`, contrib packages, and experimental packages such as `opentelemetry-configuration` (OTLP exporters track stable 1.x) | `0.66b0` |

The two tracks move in lock-step: SDK `1.45.x` pairs with contrib `0.66bx`. When the CHANGELOG
entry says "version 0.66b0", look up the paired SDK version before concluding which SDK release
introduced the change.

The definitive indicator of which track a given package follows is its version string, not its
name: a `b` suffix (e.g. `0.63b0`) means beta track; a plain SemVer (e.g. `1.42.0`) means stable.
Check with `pip show <pkg>` or the PyPI `.info.version` field; independently released packages
can follow their own version tracks.

Fetch current versions from PyPI to orient yourself:

```
WebFetch https://pypi.org/pypi/opentelemetry-sdk/json          # .info.version → stable track
WebFetch https://pypi.org/pypi/opentelemetry-distro/json       # .info.version → beta track
```

## Step 3: Find Deprecated and Renamed APIs

In the CHANGELOG output, search for:

- `Deprecated` — the old symbol still exists but will be removed in a future release.
- `Removed` — the symbol is gone; code referencing it raises `ImportError` at startup.
- `Renamed` — import path or class name changed.

**Example deprecation an audit would catch:** The SDK's `opentelemetry.sdk._logs.LoggingHandler`
was deprecated in 1.40.0 and removed in 1.46.0; before removal the class emitted a `DeprecationWarning` at construction reading "`LoggingHandler` in
`opentelemetry-sdk` is deprecated. Use the handler from `opentelemetry-instrumentation-logging`
instead." The replacement is the `LoggingHandler` class from the contrib
`opentelemetry-instrumentation-logging` package, imported as a drop-in replacement:
```python
from opentelemetry.instrumentation.logging.handler import LoggingHandler
```
On 1.46.0+ the old import fails ([CHANGELOG@v1.46.1](https://github.com/open-telemetry/opentelemetry-python/blob/v1.46.1/CHANGELOG.md)). Add the contrib package to `requirements.txt`. See `references/api.md` for wiring
details. (Note: `LoggingInstrumentor` can install the contrib handler during instrumentation and can
also inject trace context into text logs; check the current `opentelemetry-instrumentation-logging`
behavior before treating it as only a formatting helper.)

For each finding, grep the codebase for the old symbol before concluding impact:

```bash
grep -r "LoggingHandler" .  # adjust pattern per finding
```

### Released 1.44.0 / 0.65b0 audit points

When crossing this release boundary, explicitly check for:

- Imports from `opentelemetry.sdk._configuration.file`; declarative setup moved
  to the public, experimental `opentelemetry.configuration` namespace. The old
  SDK extra remains only as an install alias.
- The removed Events API/SDK; emit a `LogRecord` with `event_name` instead.
- Custom environment-carrier code: `EnvironmentGetter.get` now requires the
  source mapping as its first argument rather than using a cached environment
  snapshot.
- Custom log exporters that read `ReadableLogRecord.context`; records buffered
  by `BatchLogRecordProcessor` now carry an empty `Context()` to reduce retained
  memory.
- `ProcessResourceDetector` consumers expecting `process.command_args` or
  `process.command_line`; these privacy-sensitive attributes are now omitted by
  default and require `include_command_args=True`.
- Pre-fork servers that explicitly set `service.instance.id`; tracer, meter,
  and logger providers now refresh process-dependent resource attributes in
  the child, and the regenerated `service.instance.id` overrides the configured
  value there.
- In-place mutation of `opentelemetry.context.Context`; inherited `dict`
  mutation methods do not modify it. Use the context API to create updated
  contexts.
- Histogram configurations with non-finite or non-increasing explicit bucket
  boundaries; creating the metric stream's aggregation now raises `ValueError`.
  NaN and Inf measurements are dropped at the instrument boundary.
- `opentelemetry-instrumentation-elasticsearch`; contrib removed the package in
  0.65b0 because supported Elasticsearch clients provide native OTel
  instrumentation.

### Released 1.45.0 / 0.66b0 audit points

When crossing this release boundary, explicitly check for:

- Custom `opentelemetry._logs.Logger` subclasses; they must now implement
  `enabled()` (the Logger API, SDK, and `LogRecordProcessor` gained
  `enabled()` support).
- Code or exporters that assume primitive-only attribute values; `AttributeValue`
  is now `AnyValue` — see [api.md](api.md#attributes).
- OTLP HTTP exporters: a new `max_request_size`
  limit (default 64 MiB; larger requests are dropped; `0` disables) — see [performance.md](performance.md#exporter-configuration).
- `SimpleSpanProcessor` now drops spans ended after `shutdown()`; SDK
  self-metrics `otel.sdk.processor.{span,log}.processed` now count at
  submission and do not carry exporter failures as `error.type`.
- Metric `View` instrument-name matching is now case-insensitive, and
  tracer/meter/logger configurator scope-name matching is case-sensitive, on
  every platform.
- Declarative config: an unset `${VAR}` without default resolves to an empty value instead of
  raising; whether that becomes null depends on quoting — see [declarative-setup.md](declarative-setup.md#yaml-config).
- Contrib: `opentelemetry-instrumentation-kafka-python` dropped
  `kafka-python-ng`; `AsyncioInstrumentor.trace_to_thread` is renamed to
  `wrap_to_thread_func` (old name kept as an alias); the `anthropic`, `claude-agent-sdk`, `langchain`, and
  `weaviate` instrumentations moved to the
  [opentelemetry-python-genai](https://github.com/open-telemetry/opentelemetry-python-genai)
  repository as `opentelemetry-instrumentation-genai-<name>`. On PyPI,
  `-genai-anthropic` and `-genai-langchain` have releases; `-genai-claude-agent-sdk` and
  `-genai-weaviate-client` are unreleased skeletons (check PyPI before installing). The unprefixed
  `opentelemetry-instrumentation-anthropic` / `-langchain` / `-weaviate` names
  on PyPI belong to a different project; check a package's repository URL
  before swapping it in.

### Released 1.45.2 / 0.66b2 audit points

Contrib 0.66b2 has no changes. In core, check for:

- Metric streams above the default 2000 attribute sets now overflow — see
  [performance.md](performance.md#cardinality-limits).
- Oversized trace-context headers: `TraceContextTextMapPropagator` ignores a
  `traceparent` over 512 characters (1.45.2) and discards a `tracestate` over
  8192 characters (1.45.1).

## Step 4: Audit Semantic Convention Renames

Instrumentation libraries adopt updated semconv attribute names on their own schedule; the SDK
CHANGELOG and contrib CHANGELOG both carry these entries. Common patterns include:

- HTTP: `http.method` → `http.request.method`, `http.url` → `url.full`
- DB: `db.sql.table` → `db.collection.name`
- RPC: `rpc.system` values and metric names shift with each stable semconv release

For the canonical attribute-level mapping, cross-reference the **`otel-semantic-conventions`**
skill, which fetches the upstream semconv CHANGELOG and spec. Do not rely on memory for attribute
names — fetch the spec.

Core 1.45.0 updates `opentelemetry-semantic-conventions` to the 1.44.0
semantic-conventions release. Re-run this audit even when your application API
imports did not change.

If your code or dashboards query raw attribute names (e.g. Prometheus label names, Datadog facets,
log filters), a semconv rename is a silent breaking change: telemetry keeps flowing but queries
return no data. Treat semconv entries in the CHANGELOG with the same urgency as API removals.

## Step 5: Check Declarative Configuration

In 1.44.0 / 0.65b0, declarative configuration moved from the private
`opentelemetry.sdk._configuration.file` module to the separate
`opentelemetry-configuration` package and public `opentelemetry.configuration`
namespace. The new package remains experimental, so audit it on each upgrade.

Before upgrading, fetch the declarative configuration README and vendored schema at the tag you
are upgrading to; for the [Step 1](#step-1-fetch-the-changelogs) ceiling, use the tag-pinned rows
in [SKILL.md Sources of Truth](../SKILL.md#sources-of-truth).

Install `opentelemetry-configuration` directly. The old
`opentelemetry-sdk[file-configuration]` extra is a deprecated alias that still
installs it for compatibility.

Cross-reference the **`references/declarative-setup.md`** reference in this skill for the current
YAML schema and activation API. If a release changes the package, that reference is the
authoritative source of the updated usage pattern.

## Step 6: Verify Installed Versions Match

After identifying changes, confirm the running environment matches the target version:

```bash
pip show opentelemetry-sdk opentelemetry-api opentelemetry-configuration \
  opentelemetry-distro opentelemetry-instrumentation
```

A mismatch between `opentelemetry-api` and `opentelemetry-sdk` versions is a common source of
subtle breakage; they must be pinned to the same stable-track version.

## Cross-References

- Attribute renames and semconv mapping: **`otel-semantic-conventions`** skill.
- Declarative config schema and activation: **`references/declarative-setup.md`** in this skill.
- Version selection across languages: **`otel-sdk-versions`** skill.
