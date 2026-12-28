# `webhook_event` receiver: known quirks

Release basis: [configuration.md](configuration.md).

## Silent rejections

The receiver logs the rejections of its own checks (`required_header`, `hmac_signature`, the body checks) only at `debug` level, with `http_status_code` (observed). Rejections before its handler leave no log line, even at `debug` (observed). These are an `auth` 401, a `Content-Encoding` that is not enabled or does not decode, and a 307, 404 or 405 from the router. `otelcol_receiver_refused_log_records` counts only records parsed before the failure, so it stayed 0 for 401, for an empty body, and for a body over the default limit (observed). To find rejections, read the sender's delivery log. `service.telemetry.logs.level: debug` shows only the receiver's own checks.

## No response after `write_timeout`

The receiver [sends its response](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/receiver.go#L256-L261) only after the rest of the Collector pipeline accepts or rejects the record. Past `write_timeout`, the connection closes with no status, even when the record was accepted. With `sending_queue` disabled and a backend that took 1.2s, the backend answered 200 and the client got an empty reply (observed). A slow upload does the same (observed). A sender that retries then sends a duplicate (observed).

- Keep the exporter's `sending_queue` (on by default for `otlp_http`): the same backend then gave 200 at once (observed). That 200 means queued, not delivered ([what the caller sees](../../references/exporterhelper.md#what-the-caller-sees)). The queue is lost on a crash unless it has [`storage`](../file_storage/advanced.md#persistent-exporter-queue-survives-restart).
- Or raise `write_timeout`, up to `10s`: with `2s`, the same backend gave 200 after 1.2s (observed).

A client that disconnects first cancels the pipeline call. The record counted as refused although the backend had received it (observed).

## Secrets in telemetry

- `header_attribute_regex` does not exclude the `required_header` key: `^X-.*` stored the token as `header.X-Auth-Token` (observed). The [header code](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/req_to_log.go#L96-L107) checks only the regex, although its comment says that it skips that key. Match exact names, such as `^X-Gitlab-(Event|Instance)$`.
- With an `auth` extension, `.*` also stores the `Authorization` header. The `bearertokenauth` token and the `basic_auth` user and password became `header.Authorization` (observed).
- Query parameters become resource attributes: `?token=…` is stored, and `?service.name=…` sets `service.name` (observed).

## Split traps

| Setting | Input | Result (observed) |
|---------|-------|-------------------|
| `split_logs_at_json_boundary` | `{"a":1} garbage {"b":2}` | One record, `{"a":1}`. The rest is dropped, with 200. |
| `split_logs_at_json_boundary` | `[{"a":1},{"b":2}]` | One record: the array is one JSON value. |
| `split_logs_at_json_boundary` | `not json` | One record with the whole body. |
| `split_logs_at_newline` | `a\r\nb\n\nc\n` | Five records: `a\r`, `b`, empty, `c`, empty. |

## HMAC limits

- The signature must match the body **after** decompression. The README says "raw request body", but `confighttp` [decompresses the body](https://github.com/open-telemetry/opentelemetry-collector/blob/config/confighttp/v1.73.0/config/confighttp/compression.go#L319-L334) before the [HMAC check](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/receiver.go#L199-L218) reads it. A signature of the gzip bytes gets 401 (observed).
- The header must be the prefix plus a hex digest. An empty prefix fails validation; base64 digests do not decode.
- Only the body is signed, so a replayed request is accepted (observed).

## Scope `source` follows the configured name

The scope attribute `source` holds the configured ID. The alias gave `webhookevent/legacy` (observed), so a change to `webhook_event/legacy` breaks filters and queries on the old value. The scope name follows the component type: `otlp/webhookevent` before v0.154.0 and `otlp/webhook_event` from v0.154.0, also for alias users.

## Errors → fixes

| Error or symptom | Fix |
|------------------|-----|
| `missing receiver server endpoint from config` | Set `endpoint`. |
| `path must begin with a leading '/'` (or `health_path`) | Add the `/`. |
| `the duration specified for read_timeout exceeds the maximum allowed value of 10s` (or `write_timeout`) | Use `10s` or less. |
| `time: missing unit in duration` | Add a unit, such as `500ms`. |
| `both key and value are required to assign a required_header` | Set both. An unset `${env:…}` value gives the same error. |
| `hmac_signature.secret is required when hmac_signature is configured` (or `.header`, `.prefix`) | Set all three. An unset `${env:…}` secret gives the same error. |
| `split_logs_at_new_line and split_logs_at_json_boundary cannot be enabled at the same time` | Set only one of the two keys ([validation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.167.0/receiver/webhookeventreceiver/config.go#L122-L123)). The error names `split_logs_at_new_line`, but the real key is `split_logs_at_newline`. |
| `regex for header_attribute_regex failed to compile` | Use valid RE2 syntax. |
| `hmac_signature.secret must be at least 14 bytes when the collector runs in FIPS 140-3 mode` | Use a longer secret. |
| `request body exceeds maximum allowed size` or `http: request body too large` | Raise `max_request_body_size`. Do not use a negative value: it passes validation, but rejects large bodies, and with HMAC every body. |
| 307 | Match the sender's URL to `path`: slash, letter case, no double slash. A sender that does not follow redirects loses the event. |
| 415 `invalid encoding type` | The sender must omit `Content-Encoding: identity`. |
| 400 `unsupported Content-Encoding` | Send an encoding that `confighttp` decodes: `gzip`, `zstd`, `zlib`, `snappy`, `deflate`, `lz4` or `x-snappy-framed`. If you set `compression_algorithms`, list it there, with `""` to accept uncompressed bodies. Do not list other names: they pass validation, but each request that uses one panics and gets no response (observed with `br` and `x-gzip`). |
| 401 `HMAC signature does not match payload` | Use the same secret on both sides. The sender must sign the body before it compresses it ([HMAC limits](#hmac-limits)). |