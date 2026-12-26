# `webhook_event` receiver

| | |
|-|-|
| Kind | receiver |
| Type | `webhook_event` (deprecated alias `webhookevent`) |
| Signals | logs (Beta) |
| Distributions | contrib |
| Go module | `github.com/open-telemetry/opentelemetry-collector-contrib/receiver/webhookeventreceiver` |
| Upstream README | <https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/receiver/webhookeventreceiver> |
| Rename | `webhookevent` → `webhook_event` in **v0.154.0**; alias kept (runtime warns `"webhookevent" alias is deprecated; use "webhook_event" instead`). |

## Description

Runs an HTTP server and turns each `POST` to `path` (default `/events`) into one log record. `endpoint` is required. The body becomes a string and is never parsed, so the receiver accepts any sender but knows no event types. `split_logs_at_newline` or `split_logs_at_json_boundary` makes several records from one request. Query parameters become resource attributes, and headers that match `header_attribute_regex` become log attributes.

Authentication is off by default. `hmac_signature` checks an HMAC-SHA256 of the body, and `required_header` compares one header. A rejected request gets 401, but the default Collector logs and `otelcol_receiver_refused_log_records` do not show it ([quirks.md](quirks.md)).

The receiver sends its response only after the rest of the Collector pipeline accepts or rejects the record. A request that takes longer than `write_timeout` (default 500ms) gets no response, even when its record was stored ([quirks.md](quirks.md)).

## Main use-cases

Use when:
- A source can only push HTTP webhooks, and you want the payloads as logs.
- You need the raw payload next to telemetry from another receiver.

Avoid when:
- The source speaks OTLP — use the [`otlp`](../otlp/README.md) receiver.
- You want traces from GitHub Actions or GitLab CI/CD —  use [`github`](../../../otel-cicd/references/github-receiver.md) or [`gitlab`](../../../otel-cicd/references/gitlab-receiver.md) (`otel-cicd` skill).
- The sender signs anything other than the body with hex HMAC-SHA256 — `hmac_signature` cannot check it.

## Related components

- [`transform`](../transform/README.md) — parses the string body with OTTL `ParseJSON`.
- [`memory_limiter`](../memory_limiter/README.md) — belongs **first** in the logs pipeline.
- `otel-cicd` skill — [matching raw GitHub and GitLab payloads to traces](../../../otel-cicd/references/webhook-event-receiver.md).

## Details

- [Configuration](configuration.md) — keys, defaults, validation, and the emitted log record.
- [Verification](verification.md) — `curl` and `openssl` recipe, and why `telemetrygen` does not fit this receiver.
- [Advanced use-cases](advanced.md) — one instance per sender, parsing the body, answering before `write_timeout`, TLS and authentication.
- [Known quirks](quirks.md) — silent rejections, lost responses, split traps, HMAC limits, the rename, and an errors → fixes table.
