# Temperature Converter: architecture overview

From the approved product architecture (architecture/product-architecture.md).

## Context

Temperature Converter (TEMPC, org `valxel-eval`, data class **general**, availability tier 3) is one static web page. A person on a phone or laptop (U1) types a temperature into a Celsius or a Fahrenheit field, and the other field updates on every keystroke (PG2, A1).

What the product talks to:
- The person's browser. All parsing, validation, conversion and rounding run here, in the convert provider. web calls convert in-process. Nothing the person types leaves the device (business rules, A3).
- The OpenChoreo gateway (gateway). In dev and staging it serves the page's static files: the HTML, one JS bundle and one CSS file. This is the only network hop, and it happens only while the page loads. After load the page makes 0 requests, and its Content-Security-Policy (`connect-src 'none'`) enforces that (A3). If the gateway goes down while the page is open, conversion keeps working.
- GitHub Actions CI (github, in valxel-eval). On every pull request it builds the page and runs the unit, browser, accessibility and coverage gates (PG1–PG3, VX-5, VX-11). OpenChoreo then deploys the image to dev and staging.

The product has no backend, accounts, records, events, storage, analytics or third-party scripts. Three platform articles have nothing to govern here:
- VX-8 (a service's SLOs, logs and traces) and **VX-17** (BFF and tokens): the brief records that the gate confirmed both don't apply.
- VX-16 (events and stores): ADR-TEMPC-2 records why it doesn't apply.

The product is not deployed to production in this run.

**How the page works.** Both components live in one repo, `valxel-eval/tempc-web` (ADR-TEMPC-1, ADR-TEMPC-5).

- convert (provider) lives in src/convert/. It is a pure ES module with no DOM access and no network access, and it ships in web's bundle. It is the unit-test target (PG1, A2, VX-11), and it is the only code that decides what counts as a valid number and what number to show. Its contract:
- `parse(text, scale) -> {kind: "empty"} | {kind: "invalid", reason: "nan" | "below-zero"} | {kind: "number", value}`
    - Input is trimmed first.
    - `""`, `"-"`, `"."` and `"-."` count as empty: no result and no message.
    - A value is accepted only if it matches `^-?(\d+\.?\d*|\.\d+)$`, so `"37."` parses as 37 while the person is still typing.
    - Anything else is invalid with reason `nan`. That includes letters, a decimal comma and `1e2` (see Open).
    - Never use `Number()` or `parseFloat()` to decide what is valid. They accept `1e2`, `0x10` and `Infinity`.
    - A value strictly below −273.15 °C or −459.67 °F is invalid with reason `below-zero`. The check runs on the parsed input, before conversion. Exactly absolute zero converts normally.
- `cToF(c) = c × 9/5 + 32` and `fToC(f) = (f − 32) × 5/9`, in IEEE double precision.
- format(x):
    - rounds half away from zero to one decimal and always shows that decimal (`32.0`, `98.6`);
    - shows `-0.0` as `0.0`;
    - uses the ASCII hyphen-minus, so a result can be pasted back into the other field.
- A lint rule bans DOM, fetch, XMLHttpRequest, WebSocket and storage APIs in src/convert/.

- web (consumer) lives in src/ui/, plus the template's nginx config.
- Fields. Two `<input type="text" inputmode="decimal" autocomplete="off" maxlength="16">` fields, each with a visible <label>. The maxlength keeps values finite and keeps results out of exponent notation.
- Live update. The handler runs on the input event and calls convert synchronously. The page has no <form> submit and no button (PG2).
- Direction. The field being edited is the source, and the other field is written to. Setting a value from code doesn't fire input, so the two fields can't loop.
- Invalid input. The other field is cleared, and "Enter a number" or "Below absolute zero" appears under the source field. The message sits in a role="status" polite live region linked to the field by aria-describedby, and the field gets aria-invalid="true".
- Unexpected error. If convert throws, the handler catches it, clears the other field and shows "Enter a number". The page never shows a stale or partial value.
- Accessibility. Text and focus contrast are at least 4.5:1. The layout reflows at 375 px without horizontal scrolling. Targets are at least 24×24 CSS px (VX-9, PG3, A5).

- Headers. The repo's nginx config sends:
- `Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'none'`
- `Referrer-Policy: no-referrer`
- `X-Content-Type-Options: nosniff`
- a Permissions-Policy that turns every feature off
- no Set-Cookie

  Hashed assets get `Cache-Control: public, max-age=31536000, immutable`, and the HTML gets `no-cache`. The page registers no service worker, because an offline (PWA) version is a non-goal.

**Tests mapped to goals.** The PRD's AC ids weren't available, so this table uses the brief's ids. The planner should swap in the PRD AC ids.

| Goal or rule | Component | Test |
|---|---|---|
| PG1, A2 | convert | A Vitest table of the 20 reference pairs, checked to within 0.1 and against the exact one-decimal string |
| PG2, A1 | web | Playwright types each of the 20 inputs one key at a time and checks the other field, with no other action. It also checks the page has no button or submit control |
| Input-handling rules | convert, web | Vitest and Playwright cases: empty, lone minus, letters, below and exactly at absolute zero, decimals, negatives, `-0.0`, `37,5`, `1e2`, and a thrown error in `convert` |
| A3 | web | Playwright checks for 0 requests after `load`, an empty `document.cookie`, and 0 localStorage, sessionStorage and IndexedDB entries. Runs on pull requests and against the staging URL before sign-off |
| PG3, A5 | web | axe-core in Playwright at 375 px and 1280 px (0 WCAG 2.1 AA violations), a keyboard test that tabs through and types into every control, label checks, and a check that messages are announced through the live region. Runs on pull requests and against staging |
| VX-11 | convert, web | A pull request fails if Vitest line coverage across the whole repo is below 90% |

## Components

- convert (provider): holds the product's logic (parsing, input rules, the absolute-zero check, both conversions and one-decimal formatting) as pure functions that web calls in the person's browser, with no network endpoint (ADR-TEMPC-5), for U1 getting a correct conversion (PG1, A2) [repo: valxel-eval/tempc-web]
- web (consumer): serves the static page and runs its UI, calling convert on every keystroke and showing the result or message accessibly, for U1 converting one temperature from a recipe or weather report as they type, with no account, setup or ads [repo: valxel-eval/tempc-web]

## NFRs

- NFR-1 (reliability): 100% of the 20 reference checks match the exact formula to within 0.1 degree, and the displayed string equals the one-decimal rounding. Checked on every pull request from the first build through staging sign-off (PG1, A2).
- NFR-2 (performance): the other field updates within 50 ms of each input event on a mid-range phone, synchronously with no debounce (PG2). The page is interactive within 4 s on a Fast-3G profile. Total transfer is at most 150 KB gzipped, enforced by a size check in CI.
- NFR-3 (accessibility): WCAG 2.1 AA, with 0 axe-core AA violations at 375 px and 1280 px. Every control is reachable and usable by keyboard, every input has a visible label, and validation messages are announced through a polite live region. Checked on every pull request and against staging before sign-off (PG3, A5, VX-9).
- NFR-4 (privacy): 0 network requests after load, 0 cookies, and 0 localStorage, sessionStorage or IndexedDB entries. No third-party origins and no analytics. Enforced by the CSP and checked by Playwright against staging (A3, business rules).
- NFR-5 (security): every response carries the CSP and headers listed under Context. There is no inline script and no eval. A dependency audit (npm audit or Dependabot) blocks a pull request on high or critical issues in runtime dependencies. The goal is 0 runtime dependencies beyond the template.
- NFR-6 (availability): tier 3, best effort. Dev and staging have no SLO, on-call or redundancy. Recovery is redeploying the last good image within 1 working day, and no data can be lost because there is none.
- NFR-7 (maintainability): a pull request doesn't merge if unit-test line coverage is below 90% (VX-11). Every acceptance criterion maps to at least one automated test (VX-5).
- NFR-8 (compliance): cost stays under $25 for year one, tracked monthly (A4, VX-10). The only personal data are client IP addresses in the gateway's access logs. The gate accepted them for this private staging setup, and they must be revisited before production.
- NFR-9 (observability): no service SLOs, traces or client telemetry, because there is no service (VX-8 does not apply, per the gate). The only signals are the gateway's access logs and request metrics, which also provide the A6 and A7 user counts. No browser telemetry SDK ships.
