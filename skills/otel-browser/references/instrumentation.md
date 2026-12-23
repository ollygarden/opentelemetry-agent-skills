# Browser instrumentation catalog

Covers `@opentelemetry/browser-instrumentation` 0.8.1 through 0.15.0; later additions are marked
inline with their version (versions in [setup-sdk.md](setup-sdk.md)).

## Contents

- [Event-based instrumentations](#event-based-instrumentations-opentelemetrybrowser-instrumentation)
- [Span-based instrumentations](#span-based-instrumentations)
- [Choosing what to enable](#choosing-what-to-enable)

Choosing and configuring browser/RUM instrumentations. Browser telemetry uses **two signal shapes**;
knowing which is which tells you where each instrumentation lives and how to consume the data.

| Model | Signal | Lives in | Examples |
|---|---|---|---|
| **Event-based** | Logs API → `LogRecord` | `@opentelemetry/browser-instrumentation` + js-contrib | navigation, navigation timing, resource timing, web vitals, console, errors, user action |
| **Span-based** | Trace API → spans | `@opentelemetry/browser-instrumentation` (fetch, XHR, document-load) + classic `opentelemetry-js` / `opentelemetry-js-contrib` | fetch, XHR, document-load, long-task, user-interaction, react-load |

Many browser signals are *point-in-time facts* ("LCP was 2.1s", "a navigation happened", "an error
was thrown") rather than operations with a duration and children — modeling them as events is
cheaper than forcing a span around them. Spans remain the right model for network requests and work
with a real begin/end and parent/child relationship.

> Exact config options and captured attributes change while these packages are experimental. Confirm
> against the upstream READMEs and `package.json` `exports` (see
> [SKILL.md Sources of Truth](../SKILL.md#sources-of-truth)).

### Network context correlation

Release 0.6.0 added `ContextRegistry` and `NetworkContextRegistry` as a proposal for sharing
OpenTelemetry context between instrumentations that observe the same network operation from
different angles. The network registry indexes a completed span by URL and its `performance.now()`
window, then lets a consumer match that context to a `PerformanceResourceTiming` entry whose
`fetchStart` and `responseEnd` fall inside the window. This is intended to let resource-timing
telemetry retain the network span's trace context.

Release 0.8.0 added consolidated Fetch and XHR instrumentations. They register completed network
span context internally, and Resource Timing consumes matching context automatically. Activate this
correlation by using the 0.8.0 consolidated Fetch/XHR subpath exports together with Resource Timing;
the registry itself remains an internal API and is not an npm subpath export. Do not import its
internal source path, and do not claim this correlation for the separate opentelemetry-js Fetch/XHR
packages. Since 0.14.0 the Document Load span shares its context the same way: the Navigation
Timing event, and Resource Timing events for resources that loaded within the document load window
with no matching Fetch/XHR span, carry the `documentLoad` span context. During page load the enable
order does not matter; when enabling after load, enable Document Load first, because Navigation
Timing emits as soon as it is enabled.

## Event-based instrumentations (`@opentelemetry/browser-instrumentation`)

Entry points are subpath exports under `./experimental/*`. Each instance does nothing until
`enable()` (0.10.0+) and must not be passed to `registerInstrumentations()`; for dependency binding
see [setup-sdk.md](setup-sdk.md#register-the-instrumentations).

```typescript
import { WebVitalsInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/web-vitals';
import { NavigationInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/navigation';
import { ErrorsInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/errors';
// …also: navigation-timing, resource-timing, element-timing, long-animation-frame, user-action,
// console (events), and fetch, xhr, document-load (spans)

for (const instrumentation of [
  new WebVitalsInstrumentation(),
  new NavigationInstrumentation(),
  new ErrorsInstrumentation(),
]) {
  instrumentation.enable({ loggerProvider });
}
```

Since 0.11.0 the `applyCustomLogRecordData` hooks below are deprecated in favor of a custom
`LogRecordProcessor` registered on the `LoggerProvider` (enrich records in `onEmit`).

### Navigation (`browser.navigation`)

An event for the initial page load (hard navigation) and SPA route changes (soft navigations:
`history.pushState`/`replaceState`, `popstate`, hash changes). This is the reliable
**analytics / user-journey** signal — emitted early, unlike navigation *timing* which finalizes late.

| Option | Type | Default | Description |
|---|---|---|---|
| `useNavigationApiIfAvailable` | `boolean` | `false` | Use the [Navigation API](https://developer.mozilla.org/docs/Web/API/Navigation_API) instead of patching `history.*` (falls back when unavailable). |
| `sanitizeUrl` | `(url: string) => string` | — | Rewrite the URL before it is written to `url.full` — strip tokens, IDs, query params. |
| `applyCustomLogRecordData` | `(logRecord) => void` | — | **Deprecated (0.11.0+)**: mutate the record before emit. Thrown errors are caught + diag-logged. |

Captured attributes include `url.full`, `browser.navigation.same_document` (false = full-page load,
true = SPA route change), `browser.navigation.hash_change`, and `browser.navigation.type`
(`push`/`replace`/`reload`/`traverse`). Without `sanitizeUrl`, `url.full` is the unmodified
document URL. The README imports a `defaultSanitizeUrl` helper, but no public subpath export
provides it through 0.15.0 (no such entry in the
[0.15.0 `package.json` exports](https://github.com/open-telemetry/opentelemetry-browser/blob/browser-instrumentation-v0.15.0/packages/instrumentation/package.json)
or the `experimental/navigation` typings); write your own sanitizer (strip `user:password@`
credentials, tokens, and sensitive query params) rather than importing it.

### Navigation Timing (`browser.navigation_timing`)

Detailed page-load milestones (DNS, TCP, TLS, request, response, DOM processing) from
[PerformanceNavigationTiming](https://developer.mozilla.org/docs/Web/API/PerformanceNavigationTiming).
Use for **performance** analysis; pair with the navigation *event* for reliable counts (timing can be
lost if `load` never fires).

### Resource Timing (`browser.resource_timing`)

One event per resource the page loads (scripts, CSS, images, fonts, XHR/fetch) from
[PerformanceResourceTiming](https://developer.mozilla.org/docs/Web/API/PerformanceResourceTiming).
Defers processing to main-thread idle time (`requestIdleCallback`, Safari `setTimeout` fallback),
works in batches, captures resources loaded before it was enabled (buffered), and flushes on
visibility change.

| Option | Type | Default | Description |
|---|---|---|---|
| `batchSize` | `number` | `50` | Resources processed per batch. |
| `forceProcessingAfter` | `number` | `1000` | Max ms to wait for an idle callback before forcing. |
| `maxProcessingTime` | `number` | `50` | Max ms spent per idle callback. |
| `maxQueueSize` | `number` | `1000` | Queue size before forcing an immediate flush. |
| `initiatorTypes` | `string[]` | (all) | Restrict to specific initiator types, e.g. `['xmlhttprequest', 'fetch']`. |
| `ignoreUrls` | `(string \| RegExp)[]` | — | Drop resource entries whose URL matches. String matching is exact and case-sensitive; prefer non-stateful RegExp filters (no `g`/`y` flags) for robust endpoint filters. |

Captured data: URL, initiator type, total duration, timing phases, transfer/encoded/decoded sizes,
HTTP protocol (h1/h2/h3), redirect timing, service-worker start, render-blocking status (Chromium).
This is one of the **highest-volume** RUM signals — a content-heavy page can load hundreds of
resources. Restrict `initiatorTypes`, set `ignoreUrls` for known-noisy endpoints, or sample
aggressively (see
[performance.md](performance.md#telemetry-volume-and-cost)).

### Web Vitals (`browser.web_vital`)

[Core Web Vitals](https://web.dev/vitals/) via the Google
[`web-vitals`](https://github.com/GoogleChrome/web-vitals) library: **LCP** (loading), **INP**
(responsiveness; replaced FID), **CLS** (visual stability), plus TTFB and FCP. This event's semantic
conventions are **merged** (see the
[WebVital event](https://opentelemetry.io/docs/specs/semconv/browser/browser-events/#webvital-event)).

Semantic conventions v1.45.0 defines the released
`browser.web_vital` event (development stability; verify via the
`otel-semantic-conventions` skill, group `browser`, entry `event.browser.web_vital`) requires the
`browser.web_vital.name`, `.value`, `.delta`, and `.id` log attributes. The `.rating` and
`.navigation_type` attributes are recommended.

Semantic conventions v1.46.0 deprecates the core `browser` conventions, including this event, in
favor of the pre-release `semantic-conventions-client-side` registry.

`@opentelemetry/browser-instrumentation` 0.8.1 through 0.15.0 matches that released shape. Since
0.11.0 it also adds `browser.web_vital.navigation_id` when the browser exposes one and, with
`reportSoftNavs`, `browser.web_vital.navigation_url`; neither is in the released convention. Since
0.13.0, `includeAttribution` adds `browser.web_vital.inp.*` attributes to INP events; upstream marks
these names as experimental proposals that are not in any convention and may change in a minor
release. Its record body is unset unless `includeRawAttribution` is enabled, which adds
JSON-stringified attribution details outside the semantic-convention fields. For hand-written
reporting, put the web-vital fields in attributes, not the record body.

| Option | Type | Default | Description |
|---|---|---|---|
| `includeAttribution` | `boolean` | `false` | (0.13.0+) Add selected INP attribution as `browser.web_vital.inp.*` attributes (interaction target selector, input/processing/presentation delays, longest script); independent of `includeRawAttribution`. |
| `includeRawAttribution` | `boolean` | `false` | Set the record body to the JSON-stringified `web-vitals` attribution object (which element/event caused the metric); since 0.13.0, INP script URLs in it go through `sanitizeUrl`. |
| `applyCustomLogRecordData` | `(logRecord) => void` | — | **Deprecated (0.11.0+)**: mutate the record before emit. |
| `reportAllChanges` | `boolean` | `false` | (0.9.0+) Passed to `web-vitals`; CLS, INP, and LCP are reported on every change (FCP/TTFB unaffected), with `delta` carrying the change since the previous report. `web-vitals` recommends it for debugging, not production; raises event volume. |
| `reportSoftNavs` | `boolean` | `false` | (0.11.0+) Report metrics again after each SPA soft navigation (CLS/INP restart from zero; no TTFB); adds `browser.web_vital.navigation_url`. Chromium 151+ only; other browsers ignore it. |
| `sanitizeUrl` | `(url: string) => string` | — | (0.11.0+) Applied to `browser.web_vital.navigation_url` and (0.13.0+) INP script URLs before they are recorded. Without it, INP script URLs get the internal default redaction but `reportSoftNavs` records the raw navigation URL; set one that strips credentials, tokens, and sensitive query params. |

INP and CLS finalize near the end of the page lifecycle — they depend on the SDK flushing on
`pagehide`/`visibilitychange`.

### Console (`browser.console`)

Captures console API calls (by default `log`, `warn`, `error`, `info`, `debug`); records carry
`browser.console.method`. The `messageSerializer` option controls how console arguments become the
record body. By default, `Error` arguments become `name: message` plus the stack (0.12.0+),
other objects are JSON-stringified when possible, other values use `String()`, and the results are
joined with spaces. Capturing `log`/`info`/`debug` in production is typically noise and a PII
risk — restrict it:

```typescript
new ConsoleInstrumentation({ logMethods: ['error', 'warn'] });
```

### Errors (`exception`)

An `exception` event for every uncaught error (`window` `error`) and unhandled promise rejection
(`unhandledrejection`), reusing the existing `exception` event. Records carry `exception.message`,
plus `exception.type` / `exception.stacktrace` only when the thrown value's `name` / `stack` is a
string. Since 0.13.0, a value that is not an `Error` or an object with a string `message` is
recorded as `String(value)`. When an `ErrorEvent` has no error object but has a non-empty message
(as can happen for cross-origin scripts), the message is still emitted; rejections with a
null/undefined reason are dropped.
`applyCustomAttributes` can add fields (e.g. an app-level severity). Failures while extracting or
emitting an exception are contained and reported through SDK diagnostics rather than escaping the
global error handler.

### User Action (`browser.user_action.click`)

Captures user input events (by default `click`; since 0.9.0 this includes middle clicks via
`auxclick` and right clicks via `contextmenu`). Any `data-otel-*` attribute on the clicked element
is copied into the `browser.element.attributes` map with the prefix removed — a deliberate channel
for **non-PII** business context.

```typescript
new UserActionInstrumentation({ autoCapturedActions: ['click'] }); // default
```

```html
<button data-otel-feature="signup">Sign Up</button>
```

> `data-otel-*` values are exported verbatim — do not put PII (emails, names) in them.

User-action instrumentation also accepts the deprecated `applyCustomLogRecordData`; review that
hook, or the `LogRecordProcessor` replacing it, as untrusted-data handling and keep any added fields
bounded and non-PII.

## Span-based instrumentations

These produce **spans**. The auto bundle contains the classic fetch, XHR, document-load, and
user-interaction instrumentations; per the [SKILL.md gate](../SKILL.md#browser-specific-gates), do
not also enable their browser-instrumentation replacements. Since 0.71.1,
`auto-instrumentations-web` is deprecated in its README (not on npm) in favor of the
`@opentelemetry/browser-instrumentation` subpaths, whose telemetry differs. The other packages below
must be installed separately:

```typescript
import { registerInstrumentations } from '@opentelemetry/instrumentation';
import { getWebAutoInstrumentations } from '@opentelemetry/auto-instrumentations-web';
// Pass tracerProvider (or set the global tracer provider BEFORE this call); otherwise these
// span-based instrumentations resolve the no-op tracer at registration time and emit nothing.
registerInstrumentations({
  tracerProvider: provider,
  instrumentations: [getWebAutoInstrumentations()],
});
```

| Package | Repo | What it does |
|---|---|---|
| `@opentelemetry/browser-instrumentation/experimental/fetch` | browser | Experimental consolidated Fetch spans; correlates matching Resource Timing events. |
| `@opentelemetry/browser-instrumentation/experimental/xhr` | browser | Experimental consolidated XHR spans; correlates matching Resource Timing events. |
| `@opentelemetry/browser-instrumentation/experimental/document-load` | browser | (0.12.0+) One `documentLoad` span (`fetchStart` → `loadEventEnd`, credentials/sensitive query values redacted in `url.full`); a new trace unless (0.13.0+) the server writes its context into `<meta name="traceparent">` / `tracestate` (or the configured propagator's fields), which the span then joins as a child. No child fetch/resource spans — detailed timings come from the Navigation/Resource Timing events. |
| `instrumentation-fetch` | js | Spans for `fetch()`; injects `traceparent` (configure `propagateTraceHeaderCorsUrls`). Deprecated in its README (not on npm); see [setup-sdk.md](setup-sdk.md#dependencies). |
| `instrumentation-xml-http-request` | js | Spans for `XMLHttpRequest`; same propagation knobs. Deprecated in its README (not on npm); see [setup-sdk.md](setup-sdk.md#dependencies). |
| `instrumentation-document-load` | js-contrib | Spans for document load + navigation/resource timing (span flavor). |
| `instrumentation-user-interaction` | js-contrib | Spans for user interactions (clicks) with their async causal tree. Deprecated in its README (0.70.1+, not on npm) in favor of the event-based User Action instrumentation. |
| `instrumentation-long-task` | js-contrib | Spans for [Long Tasks](https://developer.mozilla.org/docs/Web/API/Long_Tasks_API) (>50 ms main-thread blocks). Deprecated in its README (0.70.1+, not on npm) in favor of the event-based `experimental/long-animation-frame` (browser-instrumentation 0.12.0+). |
| `plugin-react-load` | js-contrib | React mount/load spans; **deprecated** on npm (final 0.54.0) and removed from js-contrib — do not adopt. |

The js-contrib `instrumentation-browser-navigation` and `instrumentation-web-exception` packages
are separately installed, event-based alternatives to the consolidated Navigation and Errors
instrumentations above; they are not span instrumentations or part of the auto bundle. Both are
deprecated in their READMEs (not on npm) in favor of those consolidated instrumentations
(`instrumentation-browser-navigation` since 0.20.1, `instrumentation-web-exception` since 0.20.0).

`instrumentation-fetch` / `instrumentation-xml-http-request` (0.222.0 through 0.223.3 and 0.300.0
through 0.303.0) and js-contrib `instrumentation-document-load` (0.67.0 through 0.72.0) emit only
the stable HTTP semantic conventions: they have no `semconvStabilityOptIn` option and emit none of
the legacy attributes (`http.method`, `http.url`, `http.status_code`, …); query
`http.request.method`, `url.full`, `http.response.status_code`. From fetch/XHR 0.223.2 / 0.301.2,
`instrumentation-browser-navigation` 0.19.0, `instrumentation-document-load` 0.70.1 and
`instrumentation-user-interaction` 0.69.1, `url.full` redacts `user:password@` and
the semantic-convention signed-URL query keys (e.g. `sig`, `X-Amz-Signature`), not application
tokens. The browser-instrumentation Fetch/XHR (through 0.15.0) record the raw `url.full` unless you pass
`sanitizeUrl`.

### fetch / XHR cross-origin propagation

```typescript
// Same option names in the deprecated @opentelemetry/instrumentation-fetch.
import { FetchInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/fetch';

new FetchInstrumentation({
  // Required for traceparent to be sent to OTHER origins.
  propagateTraceHeaderCorsUrls: [/^https:\/\/api\.example\.com(?:\/|$)/],
  // Avoid tracing telemetry export calls themselves (prevents feedback loops).
  ignoreUrls: [/\/v1\/(traces|logs)/],
});
```

The server must list `traceparent` (and `tracestate`/`baggage` if used) in
`Access-Control-Allow-Headers`, or the preflight fails. See
[setup-sdk.md](setup-sdk.md#connecting-frontend-to-backend-traces).

## Choosing what to enable

| Goal | Enable |
|---|---|
| Page performance | Web Vitals, Navigation Timing, Resource Timing, Long Animation Frame (0.12.0+; API unavailable in Firefox and Safari) (span: document-load; the long-task span package is deprecated) |
| User journeys / analytics | Navigation, User Action |
| Error tracking | Errors, Console (`error`/`warn` only) |
| Frontend↔backend tracing | fetch + XHR span instrumentation with CORS propagation |
| Minimal footprint | Web Vitals + Errors + Navigation (low volume, high value); add the rest deliberately |
