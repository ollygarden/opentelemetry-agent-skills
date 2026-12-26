# `webhook_event` receiver: advanced use-cases

Release basis: [configuration.md](configuration.md).

## One named instance per sender

An instance has one endpoint, one path and one set of credentials, so use one per sender. Two instances cannot share a port: startup fails with `bind: address already in use` (observed).

```yaml
receivers:
  webhook_event/signed:
    endpoint: 0.0.0.0:8088
    header_attribute_regex: ^X-Event-Type$
    hmac_signature:
      secret: ${env:SIGNED_SECRET}
      header: X-Signature-256
      prefix: "sha256="
  webhook_event/token:
    endpoint: 0.0.0.0:8089
    header_attribute_regex: ^X-Event-Type$
    required_header:
      key: X-Webhook-Token
      value: ${env:TOKEN_SECRET}
```

The records carry the instance ID only in the scope attribute `source`. GitHub and GitLab headers: [`otel-cicd`](../../../otel-cicd/references/webhook-event-receiver.md#configuration).

## Parse the body and keep the source

```yaml
processors:
  transform/parse:
    error_mode: ignore
    log_statements:
      - conditions:
          - IsMatch(log.body, "^\\s*\\{")
        statements:
          - merge_maps(log.attributes, ParseJSON(log.body), "upsert")
  transform/source:
    log_statements:
      - set(log.attributes["webhook.source"], scope.attributes["source"])
```

List `transform/source` after `transform/parse`, so that a payload key cannot overwrite the source. Numbers become doubles. Bodies that are not JSON objects pass through, and broken JSON logs `failed to execute statement` (observed). Language: `otel-ottl` skill.

## Answer before `write_timeout`

The receiver sends its response only after the rest of the Collector pipeline accepts or rejects the record ([quirks](quirks.md#no-response-after-write_timeout)). Keep the exporter's `sending_queue` (on by default for `otlp_http`), or raise the limit:

```yaml
receivers:
  webhook_event:
    endpoint: 0.0.0.0:8088
    write_timeout: 5s
```

With a backend that took 1.2s, each gave 200 (observed). A queue is lost on a crash unless it has [`storage`](../file_storage/advanced.md#persistent-exporter-queue-survives-restart).

## TLS and an authenticator extension

```yaml
extensions:
  bearertokenauth:
    token: ${env:WEBHOOK_BEARER}
receivers:
  webhook_event:
    endpoint: 0.0.0.0:8443
    tls:
      cert_file: /tls/cert.pem
      key_file: /tls/key.pem
    auth:
      authenticator: bearertokenauth
service:
  extensions: [bearertokenauth]
```

`auth` also covers `health_path`, so a probe without the token gets 401 (observed). The receiver's own metrics then report `transport="https"` (observed).
