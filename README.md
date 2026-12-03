# @internal/webview-monitor

Host-configured webview session monitor (init/start/attachLifecycle steps,
error tracking, time-to-home). Shared across bank webview repos.

## Status

**Real monitor logic is live** (ticket 04): the module moved wholesale from
`vp`'s `src/utils/monitor/` — session lifecycle (`init/start/attachLifecycle/
step/http/mark/route/event/finish`), Layer-1/Layer-2 redaction, sampling,
outbox retry/backoff, and the event-stream chunker/transport. `vp` now
installs this package as a git dependency instead of owning the code
locally; see `vp`'s own `package.json` and `src/app.ts` for the real call
site. The test suite (`src/__tests__/*.spec.ts`) is ported from `vp`'s
original `src/utils/monitor/__tests__/` and exercises this package's public
API directly — no host `app.ts`/`layouts` file is involved.

## Installation

This package is **not published to any npm registry** (see ADR-0001 — ~10
known consumers didn't justify standing up and securing a private registry).
Install it as a git dependency, pinned to a tag:

```json
{
  "dependencies": {
    "@internal/webview-monitor": "github:CB-B2B/webview-monitor#v0.4.0"
  }
}
```

Pin to a specific `vX.Y.Z` tag, not a branch — see [Versioning](#versioning).

## Public API: `monitor.init(config)`

Call `init(config)` once, before `start()` / `attachLifecycle()`. `config` is
a plain object your app builds from its own `.umirc.ts` / build-time env vars.

> **This package has no built-in defaults.** Per ADR-0001 (`docs/adr/0001-monitor-package-host-supplied-config.md`
> in the host `vp` repo), every field below proven bank-specific in VPBank's
> original implementation — step list, route tables, `partnerId`, GTM key,
> API endpoints — must be supplied explicitly by every consumer, including
> `vp` itself. The package never reads `process.env.*` and never assumes any
> one bank's shape is the norm. If you omit a field, you get the validation
> behavior below, not a silently-inherited value from another bank.

### Config fields

The field list and required/optional split below reflect the config contract
decided in ADR-0002 (`docs/adr/0002-monitor-init-config-validation-contract.md`
in the host `vp` repo), whose status is **accepted** as of this writing.
Field *names* are illustrative (carried over from the `vp` decision docs);
the implementation ticket (03) is the source of truth if this README and the
shipped types ever disagree — file an issue against this repo if they do.

| Field | Required? | Validation behavior if missing |
|---|---|---|
| `steps` | **Required** | `init()` throws synchronously (fail-fast) |
| `staticRoutes` / `templateRoutes` | **Required** | `init()` throws synchronously (fail-fast) |
| `partnerId` | **Required** | `init()` throws synchronously (fail-fast) |
| `ingestUrl` / `eventsIngestUrl` | Optional | `init()` returns normally; `start()`/`attachLifecycle()` become no-ops for that session (fail-safe, monitor treated as disabled) |
| `flagUrl` | Optional | Same as above — fail-safe, no-op, same shape as an L1-disabled session |

**Why the split isn't uniform:** identity/shape fields (`steps`,
`staticRoutes`/`templateRoutes`, `partnerId`) are call-site authoring
mistakes fully inside the host developer's control, and are cheapest to
catch loud and immediate, on the very first local run — so they throw.
Network-endpoint fields (`ingestUrl`/`eventsIngestUrl`, `flagUrl`) may
legitimately be absent in some environments (e.g. local/staging) without
that being evidence the integration is *shaped* wrong, so they degrade
silently instead — consistent with `flag.ts`'s existing empty-`FLAG_URL`
behavior in the `vp` host repo and with NFR-001 ("monitor must never break
the primary experience"). There is no third "depends" category: an
unclassified future field defaults to fail-fast unless someone documents a
specific reason it behaves like a network endpoint.

### Example (illustrative — field shapes not finalized)

```ts
import * as monitor from '@internal/webview-monitor';

monitor.init({
  partnerId: 'my-bank',
  steps: ['auth_user', 'home_float_icon', 'config'],
  staticRoutes: { '/home': 'home' },
  ingestUrl: process.env.MONITOR_INGEST_URL, // optional — read by the HOST, not this package
  flagUrl: process.env.MONITOR_FLAG_URL,     // optional
});

monitor.start();
monitor.attachLifecycle();
```

The package never reads `process.env.*` itself — reading env vars and
build-time dead-code folding (`MONITOR=off`) stay the host app's
responsibility, so each bank keeps its own Terser/webpack fold intact.

## v0.4.0: `diagnostic` event type

New `EventKind` `'diagnostic'` for measurements a host wants to look at on its
own, separate from real errors (filter `type = 'diagnostic'` on the events
stream). No config change; existing event types behave exactly as before.

```ts
monitor.event({
  type: 'diagnostic',
  code: 'VIEWPORT_METRICS', // [A-Za-z0-9_.:-]{1,128}, otherwise the field is dropped
  message: 'sw=402 sh=874 iw=402 ih=840 sat=0 sab=0 dpr=3', // sanitized, cut at 512
});
```

- Always recorded: not sampled (unlike `route_view` / successful `api_call`).
- Not an error: does not count toward the 200-error cap, never coalesced.
  Counts toward the 500 sampled-event cap.
- `message` goes through the same redaction as every other event (runs of 9+
  digits are masked), so keep values short.

## v0.3.0: first-load timing and one session ID

No config and no API change: bump the tag to `#v0.3.0` and the fields below
appear. Terms follow `CONTEXT.md` (**Navigation start**, **Bundle start**,
**Home ready**, **First load**).

### New summary fields

`load` (flattened on O2 as `load_*`), read once at `finish()` from existing
browser timings (no observer). The four **milestones** (`server_response_ms`,
`html_ready_ms`, `js_start_ms`, `first_paint_ms`) are ms from **Navigation
start**; `js_download_ms` is a **duration** and `js_cached` a boolean:

| Field | Source |
| --- | --- |
| `server_response_ms` | navigation entry `responseStart` |
| `html_ready_ms` | navigation entry `domContentLoadedEventEnd` |
| `js_start_ms` | **Bundle start** (`performance.now()` at `start()`) |
| `js_download_ms` | main-bundle resource entry `responseEnd − startTime` |
| `js_cached` | main-bundle resource entry `transferSize === 0` |
| `first_paint_ms` | paint entry `first-contentful-paint` (a spinner counts): the paint end of **First load**, measured from Navigation start |

A milestone the webview doesn't provide (or reports as 0) is **absent**, never
0/null; `js_download_ms`/`js_cached` are absent when there is no main-bundle
entry (`js_download_ms` can be 0 for an in-memory cache hit). If all are
missing, `load` is dropped. Only numbers/booleans are sent, never resource
URLs. `time_to_home_ms` is unchanged (still from Bundle start to Home ready).

- `hidden_before_home`: `true` if the page was hidden at `start()` or went
  hidden before `mark('home_ready')`, else `false`.
- `boot_timed_out: true`: the watchdog already fired `boot_timeout` before
  this bundle ran (absent otherwise, never `false`).
- `session_id`: reused from the watchdog (`window.__WV_SID__`, if a valid
  UUID), so `boot_timeout`, the summary, events and `X-Session-Id` share one
  ID. No watchdog ⇒ `start()` generates its own, as before.
- `sid_weak: true`: the ID came from `Math.random` (no usable `crypto`). Same
  meaning on `boot_timeout` and the summary.

**Main bundle** = first `script` resource entry whose file name matches
`umi.js` / `umi.<hash>.js` (umi with `hash: true`); query/hash ignored.
One internal pattern (`MAIN_BUNDLE_RE`, not part of the public API) is shared with the watchdog so
`load.js_*` and `boot_timeout.load_js_downloaded` always agree.
No match ⇒ `js_download_ms`/`js_cached` absent.

### Reading a slow session

Filter by `session_id`; compare the milestones in order
(`server_response` → `html_ready` / `js_start` → `first_paint`) and read
`js_download_ms` as its own duration. Rows marked *(inferred)* follow from how
the fields are defined, not from a verified incident; treat them as leads.

| Signal | Likely cause |
| --- | --- |
| `hidden_before_home = true` | Webview paused/backgrounded: not a real slow load, check this first |
| `load_server_response_ms` large | Slow first byte: server/CDN, or network (DNS, TLS, redirects) |
| `load_html_ready_ms` ≫ `load_server_response_ms` | HTML and any synchronous script in it, which can include the bundle itself (umi's default `<script>` runs before DOMContentLoaded) *(inferred)* |
| `load_js_start_ms` large, `load_js_download_ms` large, `load_js_cached = false` | Network / bundle too big |
| `load_js_start_ms` large, `load_js_download_ms` small | Device slow to parse/execute JS |
| `time_to_home_ms` large, `load_*` small | Boot steps after Bundle start; see `steps` *(inferred)* |
| `boot_timeout` row, no summary row | Bundle never ran: `load_js_downloaded = false` ⇒ stuck on the network, `true` ⇒ stuck in JS (parse error/crash) |
| Summary with `boot_timed_out = true` | Bundle ran later than `timeoutMs` but recovered |
| Everything small, user still reports slow | Time is spent in the native app before Navigation start |

### Limits

- `hidden_before_home = false` means "not detected", **not** "stayed
  visible": some Android WebViews never fire `visibilitychange`.
- The watchdog and summary IDs only match when **both** the watchdog script
  and the bundle come from v0.3.0 (an older bundle ignores `__WV_SID__`; an
  older watchdog sends no `session_id`). Build both from the same package.
- `sid_weak` changed meaning: up to v0.2.5 the `crypto.getRandomValues`
  fallback was also flagged; from v0.3.0 only `Math.random` is (getRandomValues
  is a CSPRNG). Don't compare `sid_weak` rates across that boundary.
- `js_cached`: if the bundle is served from another origin without
  `Timing-Allow-Origin`, some webviews report `transferSize` as `0` even on a
  network fetch, so `js_cached: true` is **not reliable** for cross-origin
  bundles.
- `MAIN_BUNDLE_RE` is confirmed against TP's prod build (`UMI_ENV=prod umi
  build`: the only match among 92 JS files is `/umi.<hash>.js`). Other hosts
  with a different entry name get no `js_*` / `load_js_downloaded`.

## Boot-failure watchdog: `buildWatchdogScript({ ingestUrl, timeoutMs })`

If a host app's entire bundle (including this package) fails to load or
execute at all — 404, network failure, syntax error that kills the JS
parser before any code runs — no code living inside that bundle can ever
detect the failure, since it never ran. `buildWatchdogScript()` returns a
raw, hand-written **ES5 string** (no imports, no reference to any other
export of this package, no build-step dependency) meant to be placed in a
host's HTML `<script>` tag **before** the bundle's own script tag — same
discipline as `vp`'s existing `STRIP_ENTRY_QUERY_SCRIPT`.

Behavior:

- On execution, generates a random UUID v4 `session_id` (`crypto.randomUUID`
  → `crypto.getRandomValues` → `Math.random`) on `window.__WV_SID__` (plus
  `window.__WV_SID_WEAK__ = true` for `Math.random`), then starts a timer for
  `timeoutMs`. See [v0.3.0](#v030-first-load-timing-and-one-session-id) for
  how the bundle reuses it.
- If `window.__WV_BOOTED__` becomes `true` (set as the literal first line of
  this package's own `start()`) before the timer fires, the watchdog does
  nothing — zero network calls on a healthy boot.
- If the timer fires with no boot signal, it sets `window.__WV_TIMED_OUT__ =
  true` (the summary then carries `boot_timed_out: true` if the bundle runs
  late) and sends exactly one beacon (`sendBeacon` primary, `fetch`
  fallback, `navigator.onLine` guard, all wrapped in try/catch — mirrors
  this package's own `tryBeaconOnly`/`sendRaw`) to `ingestUrl` with
  **only** these hand-verified safe fields:
  `{ event: 'boot_timeout', session_id, sid_weak?, pathname, ts,
  load_server_response_ms?, load_html_ready_ms?, load_js_downloaded? }`.
  `load_*` have the same meaning as the summary's `load` (omitted when
  unreadable or not reached yet); `load_js_downloaded` is whether a
  main-bundle script resource entry exists yet. `session_id` is
  a random UUID, not personal data. No query string, no referrer, no
  headers, no resource URLs — there is no redaction pipeline available to
  a pre-bundle script, so only fields manually confirmed safe by
  inspection are shipped.

```ts
import { buildWatchdogScript } from '@internal/webview-monitor';

const script = buildWatchdogScript({
  ingestUrl: process.env.MONITOR_INGEST_URL || '',
  timeoutMs: 8000, // placeholder — not yet tuned against real 3G bundle-load data
});
// place `script` as a headScripts entry BEFORE the bundle's own <script> tag
```

**Testing approach**: this string can't be meaningfully unit-tested as
ordinary jsdom-run TypeScript — it's a pre-babel raw string meant for a
`<script>` tag, not a module. `src/__tests__/watchdog.spec.ts` treats it as
a black box: `new Function('window', src)(window)` evaluated against
vitest's jsdom `window`, combined with fake timers. See that file's header
comment for why this was chosen over a real-browser (Playwright) test — no
browser-automation tooling exists in this repo today, and jsdom already
covers every API the watchdog touches (`setTimeout`, `navigator.sendBeacon`,
`navigator.onLine`, `fetch`, `location.pathname`).

Per ADR-0001's **partial-adoption amendment**, a host may depend on this
export alone, ahead of migrating the rest of its monitor code into this
package — see `vp`'s `config/html.ts` for a live example.

## Versioning

Releases are tagged `vX.Y.Z` (semver) on `main`. Consumers pin
`#vX.Y.Z` in their `package.json` git dependency URL and upgrade by bumping
the tag deliberately — there is no floating "latest".

## Scope note

The extraction from `vp` (ticket 04) moved the module as-is — no behavior
change, no redesign. `STEP_NAMES`/`STATIC_ROUTES`/`TEMPLATE_ROUTES` still
ship as illustrative VPBank example constants (used as `normalizeRoute()`'s
default route table when a caller doesn't pass its own), exactly as they did
inside `vp` after ticket 03's decoupling — every consumer, including `vp`,
is expected to pass its own `steps`/`staticRoutes`/`templateRoutes` via
`init()` rather than relying on these defaults (ADR-0001).
