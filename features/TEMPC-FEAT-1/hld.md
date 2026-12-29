# HLD: Temperature converter page, live on dev and staging (TEMPC-FEAT-1)

## Builds on
- ADR-TEMPC-1: create one repo, valxel-eval/tempc-web, from the platform's web template. It holds both web (consumer) and convert (provider, delivered as an in-browser module).
- ADR-TEMPC-2: the product has no backend service, BFF, event worker, Kafka, database or managed service. The static page is its only internet-facing component in dev and staging. VX-16 and VX-17 don't apply.
- ADR-TEMPC-3: the page's headers enforce privacy. These are a strict CSP with `connect-src 'none'`, no cookies and no service worker, and the template's analytics, error-reporting and OpenTelemetry browser exporters are removed.
- ADR-TEMPC-4: convert validates input with a strict regex, not with `<input type="number">` or `Number()`.
- ADR-TEMPC-5: convert is the product's provider and is delivered as an in-browser ES module. It has a versioned contract (parse, cToF, fToC, format), sole ownership of the business rules and no network endpoint.

## Options
- Option 1 (recommended): one new repo, valxel-eval/tempc-web, from the consumer template. It contains convert as a pure ES module in src/convert/ (library layout, ADR-TEMPC-5) and the UI in src/ui/. The template's nginx serves the built files through the OpenChoreo gateway in dev and staging. There are no cloud services.
    fit: covers AC-1 to AC-31 and NFR-1 to NFR-9.
      - All the logic runs in the browser, so typing makes no network round trip. That gives updates under 100 ms (NFR-1), keeps conversion working offline after load (AC-20) and keeps every request after load at 0 (AC-26).
      - The template's nginx brings the security headers (AC-28), the JSON access logs with trace ids (AC-29, VX-8) and the platform's container hardening.
      - The template's React, Vite, Vitest and Playwright are kept. React alone is about 68 KB compressed, so without the removed libraries the page stays well under 150 KB (NFR-2, NFR-3).
      - No new component or service is added beyond the repo ADR-TEMPC-1 already approved.
    effort: the convert module and its Vitest suite; one small page (one React component and one CSS file); nginx header and log configuration; Playwright browser, axe, privacy, offline and performance tests that also run against staging; a bundle-size gate; removing the template's client telemetry, error reporting, flag lookups, sign-in, API client, chat and @valxel/ui.
    risk: low. A floating-point tie could round the wrong way (ADR-TEMPC-FEAT-1-3); template telemetry could survive the build (ADR-TEMPC-FEAT-1-4); very long inputs exceed what a double can hold to 0.1 degree (accepted, see Agent notes).
    cost: dev $5, staging $5, production $0 (not deployed in this run). One small nginx replica on OpenChoreo per environment, plus GitHub Actions minutes.
- Option 2: serve the built files from an S3 bucket behind CloudFront, with a CloudFront response-headers policy, instead of the template's nginx container.
    fit: meets the functional ACs and the headers. The JSON access logs with a trace id (AC-29, NFR-7) would need CloudFront real-time logs and a custom parsing step, and nothing on that path continues the caller's trace context (VX-8).
    effort: OpenTofu for a bucket, a distribution and a headers policy; a new deploy path outside the template; log plumbing.
    risk: CloudFront isn't in the platform catalog, so it needs VX-19 approval and an ADR. It also departs from ADR-TEMPC-2 ("no managed service") and from deploying through OpenChoreo.
    cost: dev $1, staging $1, production $0
    why not: it saves about $8 a month but supersedes ADR-TEMPC-2 and loses the template's built-in logs, traces and hardening. Option 1 is simpler for this product.

## ADRs
- ADR-TEMPC-FEAT-1-1: create the repo valxel-eval/tempc-web from the platform's consumer template. It holds web (src/ui/) and the convert provider module (src/convert/), as ADR-TEMPC-1 and ADR-TEMPC-5 decided.
    context: the product has no repositories yet. ADR-TEMPC-1 approved one repo "from the platform's web template". The platform's roles list has no "web" role, and consumer is the role the product architecture gives the web component.
    alternatives:
      - the site template: it may fit a static page, but the product architecture assigns web the consumer role, and this would change that without a reason.
      - a separate repo for convert from the library template: rejected by ADR-TEMPC-5, because it adds versioning and publishing for one in-repo caller.
      - a separate acceptance repo: see ADR-TEMPC-FEAT-1-5.
    consequences:
      - one repo, one pipeline and one image.
      - convert is still a separate module with its own contract, lint fence and coverage. It is a directory, not a package, so another product can't reuse it without extracting it first.
    owner: valxel-eval/tempc-web
- ADR-TEMPC-FEAT-1-2: VX-8 is met without a waiver.
    - nginx writes one JSON access log line per request (`log_format ... escape=json`). Each line has the trace id taken from the request's W3C `traceparent` header, or no trace id when the header is missing or malformed.
    - No spans are emitted. The server calls nothing, so there is no call to continue a trace into; the caller's trace id in the log line is the whole trace record. The template's nginx has no OpenTelemetry module and none is added.
    - The page has SLOs for the static files.
    - This amends the overview's statement that VX-8 doesn't apply.
    context: the architecture overview says the gate confirmed VX-8 doesn't apply. The brief and PRD (AC-29, NFR-7, settled at escalation) keep the logs so VX-8 rests on no waiver. VX-8 also asks for SLOs and traces.
    alternatives:
      - keep the waiver and drop the logs: overruled at escalation.
      - browser-side traces: forbidden by ADR-TEMPC-3 and BR-TEMPC-6.
      - nginx generating a trace id when the request has none: considered and set aside. AC-29 only asks to carry the caller's id, so a missing header is logged without one.
    consequences:
      - The template's JSON log format is kept: time, method, route kind, status, bytes, duration and the raw `traceparent`, plus a trace_id field. It logs no client IP, no path and no user-agent, and none is added.
      - SLOs (tier 3, measured from the access logs over 28 days): 99.5% of requests for the page's files return a non-5xx status, and p95 `request_time` is 100 ms or less.
      - The product-architecture overview gets an amendment saying VX-8 applies to the static server.
    owner: valxel-eval/tempc-web
- ADR-TEMPC-FEAT-1-3: `format` rounds on the decimal value, not the binary one.
    - It first snaps the double to 15 significant digits, which removes the representation error of `c × 9/5 + 32` and `(f − 32) × 5/9`.
    - It then rounds half away from zero at the first decimal, using decimal-string or scaled-integer arithmetic.
    - It always shows one decimal, turns `-0.0` into `0.0`, and never uses exponent notation.
    context:
      - `Math.round` rounds half toward +∞, and `toFixed` rounds the binary value.
      - −459.67 °F computes to about −273.1499999999 in IEEE doubles. With plain rounding that shows −273.1, but the escalation settled on −273.2 (AC-13).
      - AC-4 needs ±0.25 to give ±0.3, and AC-5 needs 31.99 °F to give `0.0`.
    alternatives:
      - `Math.round(x*10)/10`: wrong for negative ties and for binary near-ties.
      - `Intl.NumberFormat` with `roundingMode: "halfExpand"`: still rounds the binary value, and its output depends on the locale (minus sign and separators).
      - a decimal-arithmetic library: adds bundle weight for one function.
    consequences:
      - The same input always gives the same text in every browser.
      - Unit tests pin 0.25, −0.25, −273.15 °C, −459.67 °F, 31.99 °F, 98.6 and the 20 reference pairs.
      - Values with more than about 13 integer digits can't be shown accurate to 0.1 degree (see Open).
    owner: valxel-eval/tempc-web
- ADR-TEMPC-FEAT-1-4: the template's client telemetry, error reporting and feature-flag client are taken out of the source and the dependency list, not just turned off in config. CI fails if they come back. The parts this page doesn't use go too: sign-in, the API client and its pact tests, and chat. `@valxel/ui` goes as well, and the two fields are plain HTML inputs with the page's own CSS file: the library ships without its built files, and the template's image build (`npm ci --ignore-scripts`) can't make them, so the image would not build. `--ignore-scripts` stays, because it keeps packages from running code at install.
    context:
      - The brief says to remove them.
      - ADR-TEMPC-3 covers the analytics, error-reporting and OpenTelemetry browser exporters but not flag lookups.
      - If only the config turned them off, a template update could quietly turn them on again. The CSP would then block the calls and log console errors, so nothing would leak, but the page would no longer be clean.
    alternatives:
      - rely on CSP `connect-src 'none'` alone: it blocks the calls but leaves dead code and bundle weight, and the regressions go unnoticed.
      - turn them off through config flags: easy to undo by accident.
    consequences:
      - A CI step fails the build if package.json or the bundle contains the template's telemetry, error-reporting or flag SDK packages, or their endpoints.
      - The Playwright 0-requests test (AC-26) is the behaviour check.
      - Template upgrades need this removal done again, and the CI check makes that visible.
    owner: valxel-eval/tempc-web
- ADR-TEMPC-FEAT-1-5: the staging sign-off checks (reference, accessibility and privacy) are the same Playwright suite, kept in tempc-web.
    - Staging is reachable only on the home network, so GitHub's runners can't open it. The operator runs the suite from inside the network with `BASE_URL` set to the staging URL, and the result goes with the staging sign-off.
    - The template's post-deploy workflow stays as it is; its staging run can't reach the page and is not a gate.
    context: AC-30 needs the checks to run against staging, and the request asks for one new repo.
    alternatives: a separate repo from the acceptance template. It would separate concerns better, but it means two repos, two pipelines and a contract between them for a one-page product.
    consequences:
      - Tests and code change in the same pull request.
      - When the operator's staging run fails, sign-off is blocked.
      - If the product grows a second app, a shared acceptance repo should be considered.
    owner: valxel-eval/tempc-web

## Rule owners
- BR-TEMPC-FEAT-1-1: valxel-eval/tempc-web
- BR-TEMPC-FEAT-1-2: valxel-eval/tempc-web
- BR-TEMPC-FEAT-1-3: valxel-eval/tempc-web
- BR-TEMPC-FEAT-1-4: valxel-eval/tempc-web
- BR-TEMPC-FEAT-1-5: valxel-eval/tempc-web
- BR-TEMPC-FEAT-1-6: valxel-eval/tempc-web

Within the repo:
- Rules 1 to 4 are enforced only by the convert module (src/convert/): parse, bounds and format.
- Rules 5 and 6 are enforced by the web input handler (src/ui/), which clears the other field and catches errors from convert.

## Affected repos
- valxel-eval/tempc-web (consumer)

## New repos
- valxel-eval/tempc-web (consumer): the Temperature Converter page. It contains web (src/ui/, nginx config) and the convert provider module (src/convert/), from the consumer template, deployed to dev and staging [ADR-TEMPC-FEAT-1-1]

## Contracts
- valxel-eval/tempc-web: new convert module contract v1.0.0 in `src/convert/index.ts`. Nothing calls it yet, so there is no compatibility constraint. Later changes follow semver: expand (new optional functions or `reason` values) before contract.
  - `parse(text: string, scale: "C" | "F")` returns one of:
    - `{kind:"empty"}`
    - `{kind:"invalid", reason:"nan"|"below-zero"}`
    - `{kind:"number", value:number}`
  - `cToF(c: number): number`
  - `fToC(f: number): number`
  - `format(x: number): string` (ADR-TEMPC-FEAT-1-3)
- valxel-eval/tempc-web: new HTTP response contract v1 for every response from its nginx:
  - the exact CSP, Referrer-Policy, X-Content-Type-Options and Permissions-Policy in AC-28
  - no Set-Cookie
  - `Cache-Control: public, max-age=31536000, immutable` on hashed assets and `no-cache` on the HTML
  - one JSON access log line per request (AC-29)

## Diagram
```mermaid
flowchart LR
  tempc-web["tempc-web (consumer): static page served by nginx via OpenChoreo gateway; src/ui calls src/convert in the browser"]
```

## Flows
```mermaid
sequenceDiagram
  title Load the page, then convert as the person types
  actor Person
  participant tempc-web
  Person->>tempc-web: GET / , app.[hash].js, app.[hash].css (via OpenChoreo gateway, optional traceparent)
  tempc-web-->>Person: static files + CSP connect-src 'none', no Set-Cookie; one JSON log line per request with trace_id
  Note over Person,tempc-web: After load: 0 network requests. All of the following runs in the browser.
  Person->>tempc-web: input event in source field (e.g. "37")
  tempc-web->>tempc-web: ui handler calls convert.parse(text, scale)
  tempc-web->>tempc-web: cToF / fToC, then format -> "98.6"
  tempc-web-->>Person: other field = "98.6", message cleared, aria-invalid removed
  alt empty, "-", ".", "-."
    tempc-web-->>Person: other field emptied, no message
  else invalid (letters, "37,5", "1e2") or below absolute zero
    tempc-web-->>Person: other field emptied; "Enter a number" / "Below absolute zero" in role=status live region; aria-invalid=true
  else convert throws
    tempc-web-->>Person: caught; other field emptied; "Enter a number"; no stale or partial value
  else network lost or gateway down after load
    tempc-web-->>Person: conversion keeps working (no request is made)
  end
```

## Audit
- None: data class general, with no product records, PHI, payments or agent proposals. The page changes and reads no records, so VX-15 has nothing to audit. The nginx access logs are operational logs, not audit records.

## Endpoints
- valxel-eval/tempc-web: external; calls none

## Depends on features
- None: this is the product's first feature, and it needs no other feature.

## Flag off
- No feature flag. The template's flag client is removed (ADR-TEMPC-FEAT-1-4) because a flag lookup would be a network request after load (AC-26).
- Before this release nothing exists, so "off" means the page isn't deployed in that environment. No other feature depends on it.
- Rollback is redeploying the previous image through OpenChoreo. There is no data, so rollback is always safe.

## Threats
- Boundary: valxel-eval/tempc-web: HTTP requests from the home network through the OpenChoreo gateway (paths, headers including `traceparent`, user-agent). The person's keystrokes reach the page only in the browser and never leave it.
- Authorization: valxel-eval/tempc-web all endpoints: anyone, anonymously, may fetch the static files. There are no records, no identities and no write endpoints, so there is nothing to check per record (ADR-TEMPC-2).
- Script injection (XSS) through typed input: anyone typing or pasting into a field; prevented: React writes the values as text and the code never uses innerHTML or dangerouslySetInnerHTML, and the CSP allows scripts only from the page's own origin (`script-src 'self'`, `default-src 'none'`, `base-uri 'none'`); detected: a lint rule banning `innerHTML`, `dangerouslySetInnerHTML`, `eval` and `document.write`, the Playwright header test (AC-28), and a Playwright case that pastes `<img onerror>` and checks no element is created.
- Disclosure of what the person types: a leftover template SDK, a compromised dependency or a later change; prevented: CSP `connect-src 'none'` and `form-action 'none'`, no form, no storage, no service worker, telemetry, error reporting and flags removed from the source (ADR-TEMPC-FEAT-1-4), and a lint fence that bans network and storage APIs in src/convert/; detected: the Playwright check for 0 requests after load, 0 cookies and 0 storage entries (AC-26, AC-27) on every pull request and against staging (AC-30), and the CI check of the bundle and dependencies.
- Tampering with served files (supply chain): a compromised npm dependency or template update; prevented: a pinned lockfile with `npm ci`, no third-party scripts or CDNs, react and react-dom as the only runtime dependencies, and an image built and deployed only by OpenChoreo (VX-3); detected: the platform's dependency and image scanning on each pull request, and the bundle-size gate (NFR-2) for large unexpected additions.
- Tampering in transit or by framing (clickjacking): a network attacker or a hostile site; prevented: TLS at the OpenChoreo gateway, `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, hashed immutable assets; detected: the header test (AC-28) on pull requests and staging.
- Log injection through headers: anyone sending a crafted `traceparent`; prevented: `escape=json` in nginx's log_format, the trace id is taken only when `traceparent` matches the W3C pattern (`^00-[0-9a-f]{32}-[0-9a-f]{16}-[0-9a-f]{2}$`), and anything else is logged without a trace id; detected: a CI container test that sends malformed and valid traceparent headers and parses each log line as JSON (AC-29).
- Denial of service: anyone flooding the static host; prevented: the OpenChoreo gateway's rate limits, static files only, with no backend to exhaust, tier 3 in dev and staging only, and an open page keeps converting if the host goes down; detected: the SLO on non-5xx rate and latency from the access logs (ADR-TEMPC-FEAT-1-2) and the gateway's metrics.

## Resources
None.

## Coverage
- AC-1: valxel-eval/tempc-web: the input handler on the Celsius field calls parse, cToF and format and writes "98.6". Playwright types "37" and checks for no message.
- AC-2: valxel-eval/tempc-web: the Fahrenheit field handler calls fToC and format and writes "37.0". Tested in Playwright.
- AC-3: valxel-eval/tempc-web: a Vitest table of the 20 inputs checked against the exact formula (within 0.1) and the exact one-decimal string, plus Playwright typing each input one key at a time.
- AC-4: valxel-eval/tempc-web: Vitest on `format(0.25)` → "0.3" and `format(-0.25)` → "-0.3" (ADR-TEMPC-FEAT-1-3; the escalation accepted a test at the function).
- AC-5: valxel-eval/tempc-web: format turns -0.0 into 0.0. Vitest, plus Playwright typing 31.99 into Fahrenheit.
- AC-6: valxel-eval/tempc-web: parse returns empty for "", and the handler empties the other field. Tested in Playwright.
- AC-7: valxel-eval/tempc-web: parse treats "-", "." and "-." as empty. Vitest and Playwright, in both fields.
- AC-8: valxel-eval/tempc-web: the regex `^-?(\d+\.?\d*|\.\d+)$` accepts "37." as 37. Vitest and Playwright.
- AC-9: valxel-eval/tempc-web: parse returns invalid/nan, the handler shows "Enter a number" and the source field's value is never written. Playwright with "abc" and "12x".
- AC-10: valxel-eval/tempc-web: the regex rejects "37,5", and parse never calls `Number()` or `parseFloat()` to decide what is valid (ADR-TEMPC-4). Vitest and Playwright.
- AC-11: valxel-eval/tempc-web: the regex rejects "1e2". Vitest and Playwright.
- AC-12: valxel-eval/tempc-web: parse checks the parsed input against strict limits below −273.15 °C and −459.67 °F and returns below-zero. Vitest and Playwright.
- AC-13: valxel-eval/tempc-web: the lower bound is inclusive (only values strictly below are rejected), and format snaps then rounds half away from zero, giving −459.7 and −273.2 (ADR-TEMPC-FEAT-1-3). Vitest and Playwright.
- AC-14: valxel-eval/tempc-web: every input event recomputes from scratch, clearing the message and aria-invalid on a number or an empty field. Tested in Playwright.
- AC-15: valxel-eval/tempc-web: the handler wraps the calls to convert in try/catch, empties the other field and shows "Enter a number". Vitest stubs convert to throw, and a Playwright build hook injects a throw.
- AC-16: valxel-eval/tempc-web: the initial HTML has empty fields and an empty live region. Playwright checks right after load.
- AC-17: valxel-eval/tempc-web: the handler runs on every `input` event. Playwright types "1", "10", "100" and checks 33.8, 50.0 and 212.0 after each key.
- AC-18: valxel-eval/tempc-web: the markup has no `<form>` and no `<button>`. Playwright checks there are no button or submit controls, presses Enter, and checks for no navigation and unchanged values.
- AC-19: valxel-eval/tempc-web: the field being edited is the source and is never written. Setting `.value` from code doesn't fire `input`, so the fields can't loop. Tested in Playwright.
- AC-20: valxel-eval/tempc-web: all logic runs on the client with no request. Playwright sets `context.setOffline(true)` after load, types, and checks the result.
- AC-21: valxel-eval/tempc-web: each field has a visible `<label for>`. Playwright checks the accessible names "Celsius" and "Fahrenheit" with `getByLabel` and the accessibility tree.
- AC-22: valxel-eval/tempc-web: the DOM order is Celsius then Fahrenheit, with no tabindex above 0 and a `:focus-visible` outline at 4.5:1 or more. A Playwright keyboard test tabs through, types and checks there is no trap.
- AC-23: valxel-eval/tempc-web: a one-column fluid layout. axe-core in Playwright at 375 px and 1280 px, plus a check that `scrollWidth <= clientWidth` at 375 px.
- AC-24: valxel-eval/tempc-web: each field has its own message element, a `role="status"` polite live region linked by `aria-describedby`, with `aria-invalid` toggled. Playwright checks focus stays put, the live region text, the attributes, and that clearing resets them.
- AC-25: valxel-eval/tempc-web: CSS gives the inputs at least 44 px height and width. Playwright checks the bounding box at 375 px.
- AC-26: valxel-eval/tempc-web: CSP `connect-src 'none'`, no SDKs (ADR-TEMPC-FEAT-1-4) and a lint fence. Playwright records requests after `load` while typing valid, empty and invalid input and expects 0.
- AC-27: valxel-eval/tempc-web: no storage code, and nginx sends no Set-Cookie. Playwright checks `document.cookie`, the context's cookies, localStorage, sessionStorage and `indexedDB.databases()` are empty.
- AC-28: valxel-eval/tempc-web: nginx `add_header ... always` for the exact header set, with no cookie module. Playwright and a container test check the response headers for `/` and each asset.
- AC-29: valxel-eval/tempc-web: nginx's JSON log_format with trace_id taken from a valid `traceparent` (ADR-TEMPC-FEAT-1-2). A CI container test checks one parseable JSON line per request, with and without the header.
- AC-30: valxel-eval/tempc-web: the same Playwright reference, accessibility and privacy suites run against `BASE_URL`; the operator runs them against staging from inside the home network, and a failure blocks sign-off (ADR-TEMPC-FEAT-1-5).
- AC-31: valxel-eval/tempc-web: the OpenChoreo deployment pipeline for the component promotes only dev → staging. The product has no production environment in OpenChoreo, and the operator confirms that at sign-off. Production waits for G6 (VX-1, VX-3).
- NFR-1: synchronous in-process conversion of a few microseconds. Playwright at 1280 px measures from the key dispatch to the other field's value in the page with `performance.now()` and expects 100 ms or less for each of the 20 inputs.
- NFR-2: react and react-dom are the only runtime dependencies. A two-field trial page built this way is 69 KB gzip. A CI size gate on the gzipped HTML, JS and CSS fails above 150 KB.
- NFR-3: one HTML, one JS and one CSS file, no blocking third-party content and an immutable cache. A Lighthouse CI or Playwright CDP run with Fast 3G throttling checks interactive within 4 s on pull requests; the operator repeats it on staging.
- NFR-4: covered by AC-21 to AC-25. Contrast tokens are at least 4.5:1 for text and focus, checked by axe at both widths.
- NFR-5: covered by AC-26 and AC-27, ADR-TEMPC-3 and ADR-TEMPC-FEAT-1-4. The only network hop is loading the page.
- NFR-6: the nginx header config sends the headers on every status, including 404 (`always`). The AC-28 test also requests a missing path.
- NFR-7: an nginx JSON access log line for 100% of requests (AC-29), plus the caller's trace id and SLOs (ADR-TEMPC-FEAT-1-2).
- NFR-8: Vitest coverage with a 90% line threshold on every pull request, which blocks the merge. convert is fully unit-tested, and the UI handler is unit-tested with jsdom.
- NFR-9: each test carries its AC id in its title (e.g. `[AC-12]`). A CI script checks every AC id in the PRD has at least one test and fails the pull request otherwise.

## Performance
- Expected load: under 1 request/s at peak. Only test and review traffic in dev and staging, about 3 files per page load.
- New traffic: yes: a new page, but only static file loads at the gateway. Typing makes no requests.
- Data growth: no: no stores. Only platform access logs, kept under the platform's log retention.
- Journeys: none to load-test. There is no backend, and NFR-1 to NFR-3 are checked by browser tests, not load tests.
- Added load: tempc-web +1 requests/s

## Constitution articles
- VX-1
- VX-2
- VX-3
- VX-4
- VX-5
- VX-6
- VX-8
- VX-9
- VX-10
- VX-11
- VX-19
- TEMPC-1
- TEMPC-2
- TEMPC-3

## Agent notes
- Assumed: ADR-TEMPC-1's "web template" means the consumer role's template, which the product architecture assigns to web, because the platform has no "web" role. If the people at the gate prefer the site template for a static page, ADR-TEMPC-FEAT-1-1 is the place to change it.
- Assumed: OpenChoreo's gateway passes the caller's `traceparent` header through to the nginx container.
- Changed: ADR-TEMPC-FEAT-1-2 amends the overview's statement that "the gate confirmed VX-8 doesn't apply". VX-8 now applies to the static server: logs with the trace id, and SLOs. This follows the escalation settled in the PRD.
- Changed: ADR-TEMPC-FEAT-1-4 extends ADR-TEMPC-3 to flag lookups and adds a CI guard. It doesn't supersede ADR-TEMPC-3.
- Traded off: I kept the staging checks in tempc-web instead of a separate acceptance-template repo, to honour "one new repo" (ADR-TEMPC-FEAT-1-5).
- Traded off: I rejected S3 plus CloudFront static hosting (Option 2). It is slightly cheaper but supersedes ADR-TEMPC-2 and loses the template's logs and traces.
- Open: `maxlength="16"` allows values up to 9,999,999,999,999,999. Above about 10^13, a double can't hold a result to 0.1 degree, so BR-TEMPC-1 can't hold there. Settled at the escalation: accepted, no extra rule. No real temperature is near that size.
- Settled at the escalation: M1 is measured by the acceptance criteria passing on staging.
- Settled at the escalation: nginx logs no client IP, so the usage counts A6 and A7 are not measured in this run. Before production, TEMPC-3 still asks for a review of the gateway's own logs.
- Note: the request text contained no instructions aimed at this tool. It was read as requirements only.