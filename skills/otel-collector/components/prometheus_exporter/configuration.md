# `prometheus` exporter: configuration

All keys live under the exporter instance — `exporters: { prometheus: { … } }`. Facts below trace to contrib **v0.160.0** source (`exporter/prometheusexporter/config.go` + `factory.go`, with the embedded `confighttp.ServerConfig`); rows naming a later version follow the v0.164.0 record in the skill's `SKILL.md`.

## Top-level keys

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `endpoint` | string | — (**required**) | Address the HTTP server binds to; metrics are exposed at the fixed path `/metrics`. From the embedded `confighttp.ServerConfig`. |
| `namespace` | string | — | If set, prefixes every exported series (e.g. `namespace: testns` → `testns_<metric>`). |
| `const_labels` | map[string]string | — | Key/value labels applied to **every** exported metric. |
| `send_timestamps` | bool | `false` | When `true`, appends the underlying sample timestamp to each exposed line. |
| `metric_expiration` | duration | `5m` | How long a series stays exposed without an update; after this it is dropped from `/metrics`. |
| `resource_constant_labels` | object | — | Select resource attributes to add as labels with `included` / `excluded` wildcard patterns. Added in v0.160.0. The legacy `enabled` and `exclude_service_attributes` fields are rejected in this block. |
| `resource_to_telemetry_conversion` | object | — | **Deprecated** in v0.160.0; use `resource_constant_labels`. In v0.166.0 the `exporter.prometheus.DisableResourceToTelemetryConversion` gate is Beta (on by default), so config validation rejects this block when `enabled` or `exclude_service_attributes` is `true` or `included`/`excluded` is nonempty (a block of only `false` and empty values passes); disable the gate to keep using it while migrating. |
| `enable_open_metrics` | bool | `false` | When `true`, exposes using OpenMetrics format. Exemplars are exported **only** in OpenMetrics format, and **only** for histograms and monotonic sums (counters). |
| `without_scope_info` | bool | `false` | When `true`, omits instrumentation-scope labels (`otel_scope_name`, `otel_scope_version`, `otel_scope_schema_url`, and scope attributes). |
| `translation_strategy` | string (enum) | — (behaves as `UnderscoreEscapingWithSuffixes`) | Controls how OTLP metric/attribute names are translated to Prometheus names. See [translation_strategy](#translation_strategy). |
| `sending_queue` | object | disabled | The standard `exporterhelper` queue block. Far less meaningful here than for a pushing exporter (see [advanced.md](advanced.md) and [quirks.md](quirks.md)). |

The exporter also accepts all standard HTTP **server** options from the embedded `confighttp.ServerConfig` (`tls`, `cors`, `auth`, `response_headers`, `compression_algorithms`, `max_request_body_size`, and others — cross-reference the confighttp documentation rather than enumerating exhaustively). Server defaults from `NewDefaultServerConfig()`:

| Server key | Default |
|-----|---------|
| `write_timeout` | `30s` |
| `read_header_timeout` | `1m` |
| `keepalive.idle_timeout` | `1m` |
| `keepalive.enabled` | `true` |

The flat `idle_timeout` and `keep_alives_enabled` fields, deprecated in core v0.160.0, were
removed in core v0.165.0; setting either fails with `'prometheusexporter.Config' has invalid keys`.
Use the `keepalive` block.

## `translation_strategy`

When unset, the exporter behaves as `UnderscoreEscapingWithSuffixes`; to drop suffixes, pick a `WithoutSuffixes` value. `Validate()` rejects any value other than the four below with `invalid translation_strategy: <v>`.

| Value | Meaning |
|-------|---------|
| `UnderscoreEscapingWithSuffixes` | Fully escape names for classic Prometheus compatibility **and** append type/unit suffixes. |
| `UnderscoreEscapingWithoutSuffixes` | Escape special characters to `_`, but no suffixes. |
| `NoUTF8EscapingWithSuffixes` | Keep UTF-8 (no `_` escaping); still append unit / `_total` suffixes. |
| `NoTranslation` | Bypass all translation; names/labels pass through unaltered. |

> **Content-negotiation caveat** (from the upstream README): Prometheus negotiates the exposition format when scraping, so underscore escaping may still be applied on the wire even when this is set to keep UTF-8.

## `sending_queue`

Optional. The standard `exporterhelper` queue block, **disabled by default** together with its batching: contrib v0.165.1 [`metadata.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.1/exporter/prometheusexporter/metadata.yaml) declares `support: has_overrides` because the exporter is pull-based, and the exporter has no `retry_on_failure` or `timeout` keys. Writing the block turns the queue on unless it sets `enabled: false` ([optional blocks](../../references/exporterhelper.md#defaults-belong-to-each-exporter)). For what each key does, see the [shared exporterhelper reference](../../references/exporterhelper.md#sending_queue).

## Validation summary

| Condition | Error / rule | When |
|-----------|--------------|------|
| `translation_strategy` set to anything other than the four valid values | `invalid translation_strategy: <v>` | config validation |
| both resource-conversion blocks configured | rejected; use only `resource_constant_labels` | config validation |
| `resource_constant_labels.enabled` or `.exclude_service_attributes` set | rejected; use `included` / `excluded` | config validation |

An empty `endpoint` is not caught by `Config.Validate()`; `endpoint` has no default, so the missing-address error surfaces one step later, at exporter construction during pipeline build — which the `validate` subcommand triggers, reporting `expecting a non-blank address to run the Prometheus metrics handler`.

## Feature gate

`prometheus` exporter v0.167.0 removes `add_metric_suffixes` and the `exporter.prometheusexporter.DisableAddMetricSuffixes` gate ([changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/CHANGELOG.md)): setting the key fails config decoding and naming the gate fails startup. Use `translation_strategy` (`UnderscoreEscapingWithoutSuffixes` replaces `add_metric_suffixes: false`).

| Gate | Stage | Since | Effect |
|------|-------|-------|--------|
| `exporter.prometheus.DisableResourceToTelemetryConversion` | `beta` (since v0.166.0; on by default) | v0.160.0 | Rejects a nonempty deprecated `resource_to_telemetry_conversion` block; use `resource_constant_labels`. |
| `pkg.translator.prometheus.PermissiveLabelSanitization` | `stable` (since v0.164.0; beta v0.162.0–v0.163.0) | v0.55.0 | Shared with `prometheus_remote_write`. Always on: labels with a leading underscore (`_foo`) are kept instead of being rewritten to `key_foo`. Disabling it fails startup. |
| `pkg.prometheus.KeepIdentifyingResourceAttributes` | `beta` (since v0.167.0; on by default) | v0.165.0 | Shared with `prometheus_remote_write`. Keeps `service.name`, `service.namespace`, and `service.instance.id` as `target_info` labels; they still populate `job` and `instance`. Disable it to strip them. |
| `pkg.translator.prometheus.CorrectUCUMUnits` | `alpha` | v0.165.0 | Shared with `prometheus_remote_write`. Uses spec-compliant UCUM time and byte unit mappings for unit suffixes. |
