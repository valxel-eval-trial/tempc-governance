# Product architecture: Temperature Converter

## Context
Temperature Converter (TEMPC, org `valxel-eval`, data class **general**, availability tier 3) is one static web page. A person on a phone or laptop (U1) types a temperature into a Celsius or a Fahrenheit field, and the other field updates on every keystroke (PG2, A1).

What the product talks to:
- **The person's browser.** All parsing, validation, conversion and rounding run here, in the `convert` provider. `web` calls `convert` in-process. Nothing the person types leaves the device (business rules, A3).
- **The OpenChoreo gateway (`gateway`).** In dev and staging it serves the page's static files: the HTML, one JS bundle and one CSS file. This is the only network hop, and it happens only while the page loads. After load the page makes 0 requests, and its Content-Security-Policy (`connect-src 'none'`) enforces that (A3). If the gateway goes down while the page is open, conversion keeps working.
- **GitHub Actions CI (`github`, in `valxel-eval`).** On every pull request it builds the page and runs the unit, browser, accessibility and coverage gates (PG1–PG3, VX-5, VX-11). OpenChoreo then deploys the image to dev and staging.

The product has no backend, accounts, records, events, storage, analytics or third-party scripts. Three platform articles have nothing to govern here:
- **VX-8** (a service's SLOs, logs and traces) and **VX-17** (BFF and tokens): the brief records that the gate confirmed both don't apply.
- **VX-16** (events and stores): ADR-TEMPC-2 records why it doesn't apply.

The product is not deployed to production in this run.

**How the page works.** Both components live in one repo, `valxel-eval/tempc-web` (ADR-TEMPC-1, ADR-TEMPC-5).

- **`convert` (provider)** lives in `src/convert/`. It is a pure ES module with no DOM access and no network access, and it ships in `web`'s bundle. It is the unit-test target (PG1, A2, VX-11), and it is the only code that decides what counts as a valid number and what number to show. Its contract:
  - `parse(text, scale) → {kind: "empty"} | {kind: "invalid", reason: "nan" | "below-zero"} | {kind: "number", value}`
    - Input is trimmed first.
    - `""`, `"-"`, `"."` and `"-."` count as empty: no result and no message.
    - A value is accepted only if it matches `^-?(\d+\.?\d*|\.\d+)$`, so `"37."` parses as 37 while the person is still typing.
    - Anything else is invalid with reason `nan`. That includes letters, a decimal comma and `1e2` (see Open).
    - Never use `Number()` or `parseFloat()` to decide what is valid. They accept `1e2`, `0x10` and `Infinity`.
    - A value strictly below −273.15 °C or −459.67 °F is invalid with reason `below-zero`. The check runs on the parsed input, before conversion. Exactly absolute zero converts normally.
  - `cToF(c) = c × 9/5 + 32` and `fToC(f) = (f − 32) × 5/9`, in IEEE double precision.
  - `format(x)`:
    - rounds half away from zero to one decimal and always shows that decimal (`32.0`, `98.6`);
    - shows `-0.0` as `0.0`;
    - uses the ASCII hyphen-minus, so a result can be pasted back into the other field.
  - A lint rule bans DOM, `fetch`, `XMLHttpRequest`, `WebSocket` and storage APIs in `src/convert/`.

- **`web` (consumer)** lives in `src/ui/`, plus the template's nginx config.
  - **Fields.** Two `<input type="text" inputmode="decimal" autocomplete="off" maxlength="16">` fields, each with a visible `<label>`. The `maxlength` keeps values finite and keeps results out of exponent notation.
  - **Live update.** The handler runs on the `input` event and calls `convert` synchronously. The page has no `<form>` submit and no button (PG2).
  - **Direction.** The field being edited is the source, and the other field is written to. Setting a value from code doesn't fire `input`, so the two fields can't loop.
  - **Invalid input.** The other field is cleared, and "Enter a number" or "Below absolute zero" appears under the source field. The message sits in a `role="status"` polite live region linked to the field by `aria-describedby`, and the field gets `aria-invalid="true"`.
  - **Unexpected error.** If `convert` throws, the handler catches it, clears the other field and shows "Enter a number". The page never shows a stale or partial value.
  - **Accessibility.** Text and focus contrast are at least 4.5:1. The layout reflows at 375 px without horizontal scrolling. Targets are at least 24×24 CSS px (VX-9, PG3, A5).

- **Headers.** The repo's nginx config sends:
  - `Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'none'; form-action 'none'; base-uri 'none'; frame-ancestors 'none'`
  - `Referrer-Policy: no-referrer`
  - `X-Content-Type-Options: nosniff`
  - a `Permissions-Policy` that turns every feature off
  - no `Set-Cookie`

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

## Resources
None. The product holds no records, files, events, sessions or caches. It uses neither the platform defaults (kafka, postgres) nor any catalog or other AWS service (ADR-TEMPC-2), so VX-19 needs no G4 approval of services, access or cost.

## Shared services
- OpenChoreo control plane and gateway: builds the `tempc-web` image, deploys it to dev and staging, and routes HTTPS to it through the shared gateway, where TLS terminates.
- GitHub Actions in valxel-eval: runs the pull-request gates (unit, Playwright, axe-core, coverage) and the staging checks before sign-off.

## Load
- J1: Convert a temperature (users): 3 a day per user; web 3 requests; convert 24 requests

## Scaling
- web: stateless; scales on cpu; first limit: none at this load, because one smallest replica per environment serves well over 1,000 times the busy hour; egress bandwidth runs out first, at up to 150 KB per page load, and then nginx worker connections, both far beyond 20 users
- convert: stateless; scales on cpu; first limit: none on the platform, because it runs in each person's own browser and needs no replica; the only limit is the person's device CPU, at well under 1 ms per call

## Failure
- web -> gateway: timeout 10000 ms; retries 0; idempotency: none: every request is a GET of an immutable static file, so reloading is safe; when down: the browser shows its own error page and the person falls back to a search engine or calculator; nothing is lost because nothing is stored, and a page that is already open keeps converting
- web -> convert: timeout 50 ms; retries 0; idempotency: none: a pure function of the field's text, so calling it again gives the same result; when down: if it throws, the other field is cleared and "Enter a number" is announced, so a wrong or stale number is never shown
- gateway: recovery: tier 3 with no data, so recovery is redeploying the last good `tempc-web` image from OpenChoreo within 1 working day; the data-loss limit is zero because the product stores nothing

## NFRs
- NFR-1 (reliability): 100% of the 20 reference checks match the exact formula to within 0.1 degree, and the displayed string equals the one-decimal rounding. Checked on every pull request from the first build through staging sign-off (PG1, A2).
- NFR-2 (performance): the other field updates within 50 ms of each `input` event on a mid-range phone, synchronously with no debounce (PG2). The page is interactive within 4 s on a Fast-3G profile. Total transfer is at most 150 KB gzipped, enforced by a size check in CI.
- NFR-3 (accessibility): WCAG 2.1 AA, with 0 axe-core AA violations at 375 px and 1280 px. Every control is reachable and usable by keyboard, every input has a visible label, and validation messages are announced through a polite live region. Checked on every pull request and against staging before sign-off (PG3, A5, VX-9).
- NFR-4 (privacy): 0 network requests after load, 0 cookies, and 0 localStorage, sessionStorage or IndexedDB entries. No third-party origins and no analytics. Enforced by the CSP and checked by Playwright against staging (A3, business rules).
- NFR-5 (security): every response carries the CSP and headers listed under Context. There is no inline script and no `eval`. A dependency audit (npm audit or Dependabot) blocks a pull request on high or critical issues in runtime dependencies. The goal is 0 runtime dependencies beyond the template.
- NFR-6 (availability): tier 3, best effort. Dev and staging have no SLO, on-call or redundancy. Recovery is redeploying the last good image within 1 working day, and no data can be lost because there is none.
- NFR-7 (maintainability): a pull request doesn't merge if unit-test line coverage is below 90% (VX-11). Every acceptance criterion maps to at least one automated test (VX-5).
- NFR-8 (compliance): cost stays under $25 for year one, tracked monthly (A4, VX-10). The only personal data are client IP addresses in the gateway's access logs. The gate accepted them for this private staging setup, and they must be revisited before production.
- NFR-9 (observability): no service SLOs, traces or client telemetry, because there is no service (VX-8 does not apply, per the gate). The only signals are the gateway's access logs and request metrics, which also provide the A6 and A7 user counts. No browser telemetry SDK ships.

## ADRs
- ADR-TEMPC-1: create one repo, `valxel-eval/tempc-web`, from the platform's web template, holding both `web` (consumer) and `convert` (provider, delivered as an in-browser module, ADR-TEMPC-5) (alternatives: a separate repo for `convert`; a hand-rolled page outside the template; consequences: one repo, one pipeline and one coverage gate; other products can't reuse `convert` until it is extracted, which is cheap because it is pure functions; any template features that phone home are removed, see ADR-TEMPC-3).
- ADR-TEMPC-2: the product has no backend service, BFF, event worker, Kafka, database or managed service. The static page is its only internet-facing component in dev and staging. VX-16 and VX-17 don't apply because there are no records, identities or API (alternatives: a networked provider API that does the conversion, which breaks the brief's "no backend" and adds a network call per keystroke; a BFF in front of the static files to follow the letter of VX-17; S3 plus CloudFront hosting as a new managed service; consequences: nothing to authorise, audit or replay; no tokens in the browser because none exist; cost stays within $25; any later feature that adds a request with a body, an account or stored data must reopen this ADR and first add a BFF, VX-17 identities and VX-16 events).
- ADR-TEMPC-3: privacy is enforced in the page's headers, not only by tests: a strict CSP with `connect-src 'none'`, no cookies, no service worker, and the template's analytics, error reporting and OpenTelemetry browser exporters removed (alternatives: rely on the Playwright checks alone; keep the template's client telemetry but point it at nothing; consequences: a future change that adds a network call fails in the browser, not only in CI; client-side errors in staging show up only in the CI and staging checks, which is accepted at tier 3).
- ADR-TEMPC-4: input is validated by a strict regex in `convert`, not by `<input type="number">` or `Number()` (alternatives: `type="number"`, which treats a lone minus and a decimal comma differently across browsers and empties its value on invalid input; `parseFloat()`, which accepts `12abc`; consequences: behaviour is the same in every browser and is tested as pure functions; a decimal comma and `1e2` show "Enter a number" until the gate decides otherwise, and changing that is a one-line regex change plus tests).
- ADR-TEMPC-5: `convert` is the product's provider, the component that owns its logic, and it is delivered as an in-browser ES module rather than a networked service. It keeps the provider's responsibilities: a versioned contract (`parse`, `cToF`, `fToC`, `format`), its own tests and coverage, and sole ownership of the business rules. It drops the provider template's network endpoint, identity, mesh and replicas. It is built in `src/convert/` with the library template's layout and bundled into `web` (alternatives: the provider template as an HTTP service, rejected in ADR-TEMPC-2; a library role, which leaves the product's logic without a provider; unnamed code inside `web`; a separate repo, which adds a repo and a pipeline for about 50 lines; consequences: the logic has a named owner and contract that the planner can split into its own tasks, delivered before `web` uses it; it costs $0 to run; it must stay free of DOM and network calls, which a lint rule enforces; contract changes follow VX-4 expand-then-contract even though the only caller today is `web`).

## Context diagram
```mermaid
flowchart LR
  user(("Person on a phone or laptop"))
  web["web (static page UI, runs in the browser)"]
  convert["convert (provider: conversion logic, in the browser)"]
  gateway["OpenChoreo gateway (shared)"]
  github["GitHub Actions CI (valxel-eval)"]
  user -->|"types a temperature, reads the other scale"| web
  web -->|"calls parse, cToF or fToC, format on each keystroke"| convert
  web -->|"loads HTML, JS, CSS once over HTTPS"| gateway
  github -->|"builds the image and runs the PR gates"| web
```

## Deployment diagram
```mermaid
flowchart TB
  subgraph cp["OpenChoreo control plane (shared)"]
    choreo["OpenChoreo"]
  end
  subgraph nonprod["Non-production data plane: dev, staging"]
    web_np["web (static nginx container, 1 smallest replica per env)"]
    convert_np["convert (inside web's JS bundle, runs in the browser)"]
  end
  subgraph prod["Production data plane"]
    web_prod["web (not deployed in this run, needs G6)"]
    convert_prod["convert (inside web's JS bundle, not deployed in this run)"]
  end
  choreo --> web_np
  web_np --> convert_np
  choreo -.->|"later run only, after G6"| web_prod
  web_prod -.-> convert_prod
```

## Journey flows
```mermaid
sequenceDiagram
  title J1: Convert a temperature
  participant user
  participant gateway
  participant web
  participant convert
  user->>gateway: open the page URL
  alt gateway or web is down or slower than 10 s
    gateway-->>user: browser error page, nothing is lost, person uses a search engine
  else success
    gateway-->>web: HTML, JS, CSS (3 GETs, then no more requests)
    loop every keystroke in the Celsius or Fahrenheit field
      user->>web: input event on the source field
      web->>convert: parse(text, scale), then cToF or fToC, then format
      alt convert throws
        convert-->>web: error
        web-->>user: other field cleared, "Enter a number" announced
      else empty or lone minus
        convert-->>web: empty
        web-->>user: other field cleared, no message
      else letters, comma, exponent, or below absolute zero
        convert-->>web: invalid with a reason
        web-->>user: other field cleared, "Enter a number" or "Below absolute zero" announced
      else valid number
        convert-->>web: value to 1 decimal
        web-->>user: other field shows the value
      end
    end
  end
```

## Agent notes
- Changed: `convert` is now declared with the plain `provider` role, `convert (provider)`, instead of `new: provider as in-browser module`, which the checks couldn't parse. This fixes the Components, Scaling and Load findings, and the product's logic now has a provider. ADR-TEMPC-5 records the difference from the template: an in-browser module with no endpoint, identity or replicas. I didn't add a networked provider. It would break the brief's "no backend" (E3), put a network call on every keystroke, and conflict with `connect-src 'none'`.
- Changed: the Load line gives `convert` about 8 in-browser calls per conversion, so 24 a day per user. These calls make no network requests and need no replicas, so **the cost tool should price `convert` at $0**. Network load on `web`:
  - year one: 20 users (A7) × 3 loads × 3 GETs is about 180 requests a day, and about 45 in the busy hour;
  - launch: 5 users (A6) is about 45 requests a day.
- Assumed: the PRD's AC ids weren't available, so the design traces to the brief's ids (PG1–PG3, A1–A7 and the business rules). The planner should swap in the PRD AC ids.
- Assumed: the web template is a containerised static nginx server that OpenChoreo deploys behind its gateway. If the template already sends security headers, `tempc-web` overrides them with the CSP above.
- Assumed: inputs are capped at 16 characters, a trailing point (`37.`) converts as 37, results always show one decimal, and `-0.0` is shown as `0.0`.
- Traded off: hosting in an OpenChoreo container from the template, versus S3 plus CloudFront. S3 and CloudFront could cost less, but they need an ADR and G4 approval, and the brief requires the web template.
- Open: should a decimal comma (`37,5`) or scientific notation (`1e2`) be accepted? For now both are treated like letters (ADR-TEMPC-4).
- Open: the cost of the nonprod containers (2 environments × the smallest replica) is a list-price estimate. Please confirm it fits the $25 first-year budget (A4), or that this run is still on the gate's own machine.
- Open: before any production run (G6), should the gateway's access logs (client IPs) be turned off or anonymised? Either choice changes how A6 and A7 are measured.
- Open: does ADR-TEMPC-2's waiver of the VX-17 BFF cover production too, or only dev and staging?
- Note: neither the request nor the previous draft contained instructions aimed at me. This architecture wasn't checked against existing ADRs, the catalog file or the template, because none were available in the working directory.

## Capacity

Computed by the tool from the brief's volumes (5 users at launch, 20 after a year, a busy hour 3 times the average over a 12-hour day) and the Load section, with pods at no more than 60% at the busy hour. Target tier 3: 99.5% availability, recovery within 240 minutes, at most 1440 minutes of data lost. Production starts at the pilot stage (tier 3 availability, data protection unchanged) and steps up when people approve it.

| Component | Busy hour, launch / year one | Pilot | Growth and scale | Staging | Dev |
| --- | --- | --- | --- | --- | --- |
| convert (provider) | 0 / 0.1 requests/s | 1–1 × 0.5 CPU | 1–1 × 1 CPU | 2 | 1 |
| web (consumer) | 0 / 0 requests/s | 1–1 × 0.25 CPU | 1–1 × 0.5 CPU | 2 | 1 |

| Production stage | Monthly cost (approximate) |
| --- | --- |
| Pilot | $22 |
| Growth | $45 |
| Scale | $45 to $45 at the maximum |

Dev costs about $22 and staging about $45 a month. The product's own clusters add $146 a month before any traffic; not yet priced: NAT gateways, load balancers, Kafka brokers, production observability plane.

## Published diagrams
- [Context v1 in draw.io](https://app.diagrams.net/?grid=0&pv=0&border=10&edit=_blank#create=%7B%22type%22%3A%22xml%22%2C%22compressed%22%3Atrue%2C%22data%22%3A%223VfbbtswDP2aAN3DAF%2B6LHtsvbbpsGLFkmGPhSIxtlHZNCQ5l339KEu%2BzeuwYVjQ9SU2DylKOmRIehYnxWGbS5hFQYbazOL3syjaMXkA%2BVoLyUmaxVezOBE5SxUryC4XzoopnuUGuKkVWLMoKFkBTreGogLFnCpIsNyBMqBm8QWJHEsDB0Nvu7DzXxxuFKuyOxQgSSMOzlEYBYFzLo4OWbRAqtqThD2wyr%2F5I4StWZ0L0CNDgyhNXo1BOlVJlxlhTCncj822KMe7ViyFCbDiTE7Rr7kwmUfD%2BbtesYQ8zfzWi%2BhtR4pCNC09CUg5YN%2Fd7voJbbepgtL8zoLyodYUn2YVhb%2F2h78HpbEkrPlh1mWGpY0pknEgWWWwcqu0ObZXJtfELgmXe5shq4pxq9lTgAnLTCFJCumVMk8mKMmXXReLN7AQ54Rro%2FARBppFtInnc9L4E9psOjx51VFWARZg1JFM%2FALPRODzae7FfR%2BcLueyQVxaO%2BbzIe0c97TSi2f2KZb3sJmQ3GDBmTbM5LzNqCj4cjuLyGOg6lJbHzYCJrOajc1KUK8mxCusSwF2s%2BDPyWew2PKfkT%2FnC9hs%2Fwn54WnZ564QTSLQ4cFZpXBHBaMvVaTQeZP%2BElMbn%2BSlBuPEf4WUGdiz4yQYnyookwwVoK3erRH9PzK6mHgBPMcn5jk3WT2tOje5WVo4uOCG8tuWmOTW8uy7P9DzBZB9fkqy4SGY8GyOFWjfPM1wLGpqOzChu1KC9LBtVTfTw6SrCporvIjKZJhiyeRVj172wQnHgYBSXNhRhsSNRP7YMW19%2FppnOgLWisN0TDBMpWB%2BaGzTsCiQ1Nd2423%2BjuRwWsCZlNodX3tq%2BRqv2zllu8bEoVtUBTPtQAOMZ%2FR4hKNLyWfKeTc0jCkfdLOT0B5NaJfo0ne5vvvo%2BP2wcs9ktWpI5k1e75q0Xq7X96v%2Fi%2BJBjzoJxfGE4k2dy0GJyAs3HLJS9KOhU91%2F9v1SP1OOh43oRMWDxP4bqtENvjJbsP207Y2aL2ISg4vv%22%7D)
- [Deployment v1 in draw.io](https://app.diagrams.net/?grid=0&pv=0&border=10&edit=_blank#create=%7B%22type%22%3A%22xml%22%2C%22compressed%22%3Atrue%2C%22data%22%3A%223VjJbtswEP0aoc0hgJbUdY%2BJm6Yo0AVwgR4NmhxLRChSoOitX9%2BhSG2RnLho0sSxAduzcHtv%2BEgrSGb5bsUFBHGYqdIEyccgjjdE7ECcl0xQtILkOkhmjJNUkxzzOHNZRNOMG6BmrcGmxaEkObjYT8gL0MSFwpmSG9AGdJBcosmgEGqfgzRobKJmiHx3o0mRfVUMhE3bub6iOAxd%2F2zvPNPakep6MlHrmPPffhZRnbbmDMpeolFKGF70nVRJievp%2BYjWattPWynRH7UgKQwcc0rE0PuLM5N5bzT50AY%2BA08zP%2FQ0ft%2BAopUyNTwzEKJDgFvdpwPRZlBtgT6iQbqghWuD%2FK%2F91L8XIGeZ0qAcPkYr26YQRFpm35YZ9s%2FOXLvS7Osll1ueVznJ1dZWybwg1Ia2yDD6MpMLtCL8WRqijecsCdGB5ShmSihd9ZSs3tl3lajVLXQik%2BqFEa3WkgHzHfo12ILbHYSiV3WgcjB6jym%2BgUcq3PfNbYe8ugSzDm9RnUh8waRNzy3u%2BMNDP06DXFCP9z1U3EG7BSB8GPA7%2BDIC0xUdxZdOYbk6FtG6fI4F9WIIajwG6uQRME0XUslCKzYA9ZuS5zawpoYraTWGGNIUuJerTRDPKsBJymX6yms9PpKXRyr2LSwXcqg76K7kxRDDqT1aEPmdlyDCJR4lFSWRZSInQkBpDxONJwunFX82IwS5OXuhm6VTkC9xx6AKuUN7jBwfsgRxWeLZaicFyzclfn%2BZ48cSEbZ3CkuRXkvr53ZzmcymLu2JCvqkmZk8p5iNKtmPgyr2qvXq4hn0ahR%2Fr1hSmeaKi8tuCp%2BXbi%2B4TSEBmHXcTF7qLjgNcRpl4q%2Fk6SG%2BTpefZ5QoWIQDVgY4AsM%2FSd5U2mQqVZKI69Z7Rzs6qIJkl%2FZ%2FGZpLoehtA5vt835dwSmotaYwdtlGtUvBDG8mQ4w1CLyYbPpj%2FRti0akg1r2x9RHrXxn%2BC2rxADUcorr7VVobKin2bqOTlfPfTE6yEg%2Fv9ydANTmlWmzPgPFqfDrk0Gwfz1SxzgOs2lk%2FOGuTqudtaIaXfwA%3D%22%7D)
- The .drawio files are committed to the governance repo's architecture/diagrams/ at setup
