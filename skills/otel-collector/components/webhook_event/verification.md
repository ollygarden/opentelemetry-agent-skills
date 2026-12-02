# `webhook_event` receiver: verification

See [Verification harness](../../SKILL.md#verification-harness) for how to run this end-to-end.

`telemetrygen` does not fit this receiver. With `--otlp-http-url-path /events` it can reach the port, but the record body is then binary OTLP (observed with v0.166.0), and it cannot sign a body. Use `curl` and `openssl`. This recipe ran on `otel/opentelemetry-collector-contrib:0.166.0`; commands are bash.

Config (`webhook.yaml`):

```yaml
receivers:
  webhook_event/signed:
    endpoint: 0.0.0.0:8088
    header_attribute_regex: ^X-Event-Type$
    hmac_signature:
      secret: ${env:WEBHOOK_SECRET}
      header: X-Signature-256
      prefix: "sha256="
  webhook_event/split:
    endpoint: 0.0.0.0:8089
    split_logs_at_json_boundary: true
exporters:
  debug:
    verbosity: detailed
service:
  pipelines:
    logs:
      receivers: [webhook_event/signed, webhook_event/split]
      exporters: [debug]
```

Start the Collector and wait for it:

```bash
WEBHOOK_SECRET=dummy-secret-123
docker run -d --name whcol -e WEBHOOK_SECRET=$WEBHOOK_SECRET \
  -p 127.0.0.1:8088:8088 -p 127.0.0.1:8089:8089 \
  -v "$PWD/webhook.yaml:/etc/otelcol-contrib/config.yaml" \
  otel/opentelemetry-collector-contrib:0.166.0
for _ in $(seq 30); do curl -sf -o /dev/null localhost:8088/health_check && break; sleep 1; done
```

Send one signed request, two that must fail, and one that loses data:

```bash
BODY='{"id":42,"action":"opened"}'
SIG=$(printf %s "$BODY" | openssl dgst -sha256 -hmac "$WEBHOOK_SECRET" | sed 's/^.* //')
send() { curl -s -o /dev/null -w '%{http_code}\n' "$@"; }
send -H "X-Signature-256: sha256=$SIG" -H 'X-Event-Type: issue' -d "$BODY" 'localhost:8088/events?team=a'
send -d "$BODY" localhost:8088/events                                       # no signature
send -H "X-Signature-256: sha256=$SIG" -d '{"id":43}' localhost:8088/events # changed body
send -d '{"a":1} garbage {"b":2}' localhost:8089/events                     # data loss
sleep 1
docker logs whcol 2>&1 | grep -E 'LogRecord #|-> (team|source|header)|Body:'
docker logs whcol 2>&1 | grep -c 'HMAC'
```

Expected output (observed):

```
200
401
401
200
     -> team: Str(a)
     -> source: Str(webhook_event/signed)
LogRecord #0
Body: Str({"id":42,"action":"opened"})
     -> header.X-Event-Type: Slice(["issue"])
     -> source: Str(webhook_event/split)
LogRecord #0
Body: Str({"a":1})
0
```

This proves four facts:

- The signed request becomes one record. Its query parameter is a resource attribute, and its header is a string array.
- The unsigned and changed requests get 401 and leave no log line: the final `0` counts lines with `HMAC`.
- The JSON split dropped `{"b":2}`, and the sender still got 200.
- The scope attribute `source` names the instance.

Tear down:

```bash
docker rm -f whcol
```
