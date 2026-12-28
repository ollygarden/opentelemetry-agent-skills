# `webhook_event` receiver: configuration

Facts trace to contrib **v0.167.0** [`receiver/webhookeventreceiver`](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.167.0/receiver/webhookeventreceiver) and core **v0.167.0** [`config/confighttp`](https://github.com/open-telemetry/opentelemetry-collector/tree/v0.167.0/config/confighttp). Version notes come from the [contrib v0.167.0 changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/CHANGELOG.md). "Observed" marks behavior seen on `otel/opentelemetry-collector-contrib:0.167.0`. Values hold for the named releases; check the current release before relying on them.

## Typical config

```yaml
receivers:
  webhook_event:
    endpoint: 0.0.0.0:8088
    hmac_signature:
      secret: ${env:WEBHOOK_SECRET}
      header: X-Hub-Signature-256
      prefix: "sha256="
```

## Keys

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `endpoint` | string | — | Required. |
| `path` | string | `/events` | `POST` only. Must start with `/`. |
| `health_path` | string | `/health_check` | `GET` only. Must start with `/`. |
| `read_timeout` | duration | `500ms` | Maximum `10s`. The default limits headers only; a set value also limits the whole request (observed with `2s`). |
| `write_timeout` | duration | `500ms` | Maximum `10s`. See [lost responses](quirks.md#no-response-after-write_timeout). |
| `max_request_body_size` | int (bytes) | `102400` (100 KiB) | Limits the whole request body after decompression, not each split record (observed). A body over the limit gets HTTP status 400. An explicit `0` [sets the limit to 20 MiB](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/config.go#L112-L114) (observed), not "no limit". The upstream README says that the default comes from [`confighttp`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.167.0/config/confighttp/server.go#L36) (20 MiB), but this receiver has its own default, 100 KiB, set in [`factory.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/factory.go#L30-L49). |
| `required_header.key`, `.value` | string | — | Set both or neither. The value is compared in constant time and redacted in printed config since v0.166.0. |
| `hmac_signature.secret`, `.header`, `.prefix` | string | — | Set all three or none. HMAC-SHA256, hex digest. Since v0.157.0. |
| `header_attribute_regex` | string (RE2) | — | Matches canonical header names. It can match credential headers, such as the `required_header` key and `Authorization` ([quirks](quirks.md#secrets-in-telemetry)). |
| `split_logs_at_newline` | bool | `false` | One record per line. Cannot be set with the next key. |
| `split_logs_at_json_boundary` | bool | `false` | One record per top-level JSON value. |
| `convert_headers_to_attributes` | bool | `false` | The upstream README says that it adds all request headers as attributes, but the receiver only [declares the key](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/config.go#L46) and no code reads it, so it does not convert the headers into attributes (observed). Use `header_attribute_regex` instead to add the headers that match it as attributes. `header_attribute_regex` does not skip the `required_header` key, so use it with exact header names, because `.*` stores the `required_header` value ([quirks](quirks.md#secrets-in-telemetry)). |

### Inherited HTTP keys

`tls`, `auth`, `cors`, `compression_algorithms`, `keepalive` and the other [`confighttp` server keys](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.167.0/config/confighttp/README.md#server-configuration) sit beside the keys above. Differences in this receiver:

- `read_header_timeout` has no effect: the receiver replaces it with `read_timeout`.
- A non-empty `compression_algorithms` list must contain `""` to accept uncompressed bodies (observed).

## Authentication

| Method | Checks | Covers `health_path` |
|--------|--------|----------------------|
| none (default) | nothing | no |
| `required_header` | one exact header value | no (observed) |
| `hmac_signature` | the body, after decompression | no (observed) |
| `auth` | an authenticator extension | yes (observed) |

With `required_header` and `hmac_signature` together, a request must pass both (observed).

## Emitted log record

| Part | Content |
|------|---------|
| Body | The request body, or one split part, as a string. |
| Timestamp | Observed timestamp only. No severity and no trace context. |
| Resource attributes | Query parameters: first value only, empty values skipped. |
| Log attributes | `header.<Canonical-Name>` string arrays, only with `header_attribute_regex`. |
| Scope name | `otlp/webhook_event` |
| Scope attributes | `source` = the configured ID, `receiver` = `webhook_event`. |

Split rules and data loss: [quirks.md](quirks.md#split-traps).

## Responses

| Status | Cause |
|--------|-------|
| 200 | The pipeline accepted the records. The body is empty. |
| 307 | The path differs by a trailing slash, letter case or a double slash. |
| 400 | Empty body, body too large, failed read, or an unsupported `Content-Encoding`. |
| 401 | Failed `required_header`, `hmac_signature` or `auth`. |
| 404, 405 | Unknown path; wrong method. |
| 415 | `Content-Encoding: identity` (observed). |
| 500 | The pipeline returned an error. The body holds the error text, which can show the exporter's endpoint URL to the sender (observed with `otlp_http`, `sending_queue` and `retry_on_failure` disabled). With the default queue, a failed export is not returned ([what the caller sees](../../references/exporterhelper.md#what-the-caller-sees)). |
| none | The connection closes with no status: `write_timeout` passed ([quirks](quirks.md#no-response-after-write_timeout)), or the request used an encoding that `compression_algorithms` lists but `confighttp` cannot decode, so it panicked ([errors](quirks.md#errors--fixes)). |
