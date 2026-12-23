---
title: OpenTelemetry Semantic Conventions
read_when: Choosing released semantic convention attributes for instrumentation
---

Do not load the full semantic convention spec into context. Query only the needed released group with `./scripts/query-otel-semantic-conventions.sh`.

Use:
- list groups: `./scripts/query-otel-semantic-conventions.sh --groups`
- group lookup: `./scripts/query-otel-semantic-conventions.sh http`
- kind lookup: `./scripts/query-otel-semantic-conventions.sh http spans`
- exact entry: `./scripts/query-otel-semantic-conventions.sh http http.request.method`
- local checkout mode: `OTEL_SEMCONV_REPO=/path/to/semantic-conventions ./scripts/query-otel-semantic-conventions.sh http`

Rules:
- use `--groups` first if you do not already know the right group
- start with one group
- use the one-argument form first to discover the current released attribute ids and available kinds
- pass a listed kind as the second argument to list the released entries of that kind
- pass an exact entry id as the second argument to return its upstream definition block
- the script resolves the latest released semantic conventions version and reads released YAML model files under `model/<group>/` from that tag
- definition/2 registry attributes, signal definitions, and refinements introduced in v1.44 are parsed by their schema entry keys; provider files with neutral filenames (messaging since v1.44; rpc, db and android since v1.45) are included under the spans, metrics, and common kinds
- deprecated model files and directories are excluded from lookup results
- the core semantic-conventions repository has `model/manifest.yaml` since v1.43.0; use it as release metadata, not as a convention group
- `gen_ai.*`, OpenAI, and MCP conventions live in [`open-telemetry/semantic-conventions-genai`](https://github.com/open-telemetry/semantic-conventions-genai) since v1.42.0; do not treat deprecated stubs under the core repository as current guidance
- `browser`, `session`, `app`, and `device` conventions are deprecated in core since v1.46.0 in favor of [`open-telemetry/semantic-conventions-client-side`](https://github.com/open-telemetry/semantic-conventions-client-side) (only `-dev` pre-release tags when core v1.46.0 shipped); their core files moved under `deprecated/`, so `--groups` no longer lists them
- span refinement ids follow `{area}.{kind}.{name}` since v1.46.0 (for example `span.http.client.request`); rely on the one-argument or kind listing for exact ids

Common groups:
`http`, `db`, `messaging`, `rpc`, `network`, `url`, `server`, `error`, `user-agent`, `service`, `cloud`, `k8s`, `process`, `otel`, `log`, `exceptions`
