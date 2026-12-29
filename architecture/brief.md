# Product brief: Temperature Converter

## Problem
A person on a phone or laptop is reading a recipe or a weather report, and the temperature is in a scale they don't think in. In their words, they want to type a temperature and see it in the other scale, Celsius or Fahrenheit, as they type.

Today they might:
- read a search engine's inline answer,
- do the arithmetic (×9/5 + 32) on a calculator or in their head,
- use a converter site with ads and tracking, or
- guess.

We don't know how often this happens or what the mistakes cost them. That evidence is missing, not negative (E1, E7).

## Users
- U1: One person on a phone or laptop: checking a recipe or a weather report and needing one temperature converted between Celsius and Fahrenheit right away, with no account, no setup and no ads.

## Goals
- PG1: Conversions are correct in both directions (measure: 100% of the 20 reference checks match to within 0.1 degree in an automated test on every pull request, from the first build through staging sign-off. The checks are the 10 reference values, Celsius to Fahrenheit and Fahrenheit to Celsius.)
- PG2: The result updates as the person types, with no button or submit (measure: an automated browser test on every pull request types each of the 20 reference inputs into its field, and in 100% of cases the other field shows the correct value to one decimal with no other action, from the first build through staging sign-off)
- PG3: Everyone can use the page on phone and laptop (measure: on every pull request and on the staging build before sign-off, automated checks show every control reachable and usable by keyboard, every input with a label, and 0 WCAG 2.1 AA failures at phone (375 px) and laptop (1280 px) widths)

## Evidence
- The intended user is one person on a phone or laptop checking a recipe or a weather report (E1)
- The product converts between Celsius and Fahrenheit only, live as the person types (E2)
- It runs entirely in the browser, with no accounts, storage, backend or tracking (E3)
- Success means 100% of 10 reference values match to within 0.1 degree (E4)
- It is a static page from the web template that deploys to dev and staging only, with a $25 first-year budget, under the general data class (E5, E6)
- Hand conversion may be error-prone, but this claim is unsourced (E7)
- Search engines already answer this conversion inline, so a dedicated page is a convenience rather than a necessity. This claim is also unsourced (E8)

## Assumptions
- A1: We believe a converter that updates as the person types meets the need without a convert button; test: an automated browser test on every pull request, from the first build through staging sign-off, shows the correct converted value after each keystroke for all 20 reference checks, with no button or submit on the page (PG2).
- A2: We believe correctness is the outcome that matters most to this user; test: all 20 reference checks match to 0.1 degree in an automated test on every pull request, from the first build (PG1). The checks are: −40/−40, −10/14, 0/32, 10/50, 20/68, 25/77, 37/98.6, 100/212, 180/356 and 220/428, in both directions.
- A3: We believe the page works for this user without any storage or tracking; test: an automated browser test against the staging build, before sign-off, records 0 network requests after load and 0 cookies, local storage or session storage entries.
- A4: We believe the static page fits within the $25 first-year budget; test: actual hosting and build cost, tracked monthly, stays under $25 by month 12.
- A5: We believe the page is usable on a phone and meets WCAG 2.1 AA (VX-9); test: on every pull request and on staging before sign-off, automated checks find every control reachable and usable by keyboard, every input labelled, and 0 AA failures at 375 px and 1280 px widths (PG3).
- A6: We believe that, because the page stops at staging, its only users at launch are the team, at most 5 people; test: distinct client addresses in the staging host's access logs in the first week after the staging release.
- A7: We believe staging use stays at or below 20 people in year one; test: distinct client addresses in the staging host's access logs at month 12.

## Non-goals
- Kelvin, Rankine or any scale other than Celsius and Fahrenheit, because the request limits the product to these two.
- Other conversions recipe readers might expect, such as weight, volume or oven gas marks.
- Accounts, saved history, favourites or stored preferences, because the request rules out storage.
- Analytics, tracking, cookies or a backend of any kind.
- Production deployment in this run, which the gate confirmed is out of scope.
- A native mobile app or an installable or offline (PWA) version, because the deliverable is a single web page.
- Hand testing as a gate. A hallway test and a manual screen-reader pass are later work that blocks no goal, assumption or sign-off.

## Business rules
- Every conversion shown matches the exact formula (°F = °C × 9/5 + 32 and its inverse) to within 0.1 degree.
- Results are shown to one decimal place.
- The page converts only between Celsius and Fahrenheit.
- Empty input or a lone minus sign shows no result and no message.
- Input with letters, or a value below absolute zero (−273.15 °C / −459.67 °F), shows a short message and no number.
- The page makes no network requests after it loads and sets no cookies, local storage or other client storage.
- The page itself collects, sends and stores no data about the person.

## Scope
- One static web page from the web template that converts Celsius to Fahrenheit and Fahrenheit to Celsius live as the person types.
- Results shown to one decimal place.
- Input handling:
  - Empty input or a lone minus shows no result.
  - Letters, or a value below absolute zero, show a short message (e.g. "Enter a number" or "Below absolute zero") and no number. The message is announced to screen readers.
  - Decimals and negatives convert normally.
- A responsive layout for phone and laptop that meets WCAG 2.1 AA (VX-9).
- Automated testing on every pull request:
  - the 20 reference checks (10 values, both directions),
  - the live-update behaviour,
  - the input-handling rules,
  - keyboard reachability, input labels, and 0 AA failures at 375 px and 1280 px,
  - unit-test line coverage at or above 90% (VX-11),
  - every acceptance criterion mapped to at least one automated test (VX-5).
- Deployment to dev and staging only.
- VX-8 (service SLOs, logs and traces) and VX-17 (BFF) do not apply, because there is no backend or service. The gate confirmed this.

## Scale
- launch: 5 users (A6)
- year one: 20 users (A7)
- busy hour: 3 times the daily average, over a 12-hour day
- where: wherever the team is. There is no geographic restriction, because the page is static and holds no data.

## Availability
- tier: 3: if the page is down, one person goes back to a search engine or a calculator. Nothing is lost, no one else is affected, and the page is not in production in this run.

## Data class
- general: the page stores, sends and receives nothing about the person. All computation happens in the browser, on a number the person types and then discards.

## Compliance
- WCAG 2.1 AA (platform article VX-9): the page must be perceivable, operable and understandable by keyboard and screen reader on phone and laptop, with sufficient contrast and labelled inputs. In this run this is verified by automated checks.
- Privacy regulation (e.g. GDPR, CCPA): the page itself collects, stores and sends no personal data and sets no cookies, so it needs no consent or notice. The static host's access logs, which hold IP addresses, are accepted for this private test setup. They must be revisited before any production deployment.

## Risks
- **Little reason to use the page over a search engine's inline answer (E8):** the differentiator goes to the gate as an open question before any features beyond the core page are built. The first slice stays small, so the cost of being wrong is low.
- **Floating-point rounding pushes a displayed value outside 0.1 degree or makes it look odd (e.g. 98.60000001):** results are rounded to one decimal for display, and the 20 reference checks run on every pull request (PG1, A2). Rounding to one decimal adds at most 0.05 degree, which is within tolerance.
- **Edge-case input behaves inconsistently** (letters, a lone minus, values at or below absolute zero, a decimal comma, scientific notation): the rules are fixed in Business rules, and each case gets acceptance criteria and automated tests. Decimal comma and "1e3"-style input go to the gate (Open).
- **Automated accessibility checks miss issues a person would catch** (e.g. confusing announcements, poor focus order in practice): the automated checks gate every pull request, and a manual screen-reader pass is recorded as later, non-blocking work.
- **Automated tests prove the live-update behaviour, not that people prefer it (A1):** this is accepted for this run. A hallway test is later, non-blocking work.
- **Host access logs hold IP addresses:** accepted for this private test setup by the gate, and revisited before any production.
- **Overspending the $25 budget:** cost is tracked monthly (A4) and escalated per VX-10. This run is on the gate's own machine.

## Product
- id: TEMPC
- org: valxel-eval
- repo prefix: tempc-
- budget: 25
- run budget: pilot 400; growth 1500; scale 4000

## Agent notes
- Assumed: the only users in this run are the team, so the Scale numbers (5 at launch, 20 in year one) rest on A6 and A7. Both are counted from the staging host's access logs, not from market data.
- Assumed: "below absolute zero" means strictly below −273.15 °C or −459.67 °F. Exactly absolute zero converts normally.
- Assumed: the phone and laptop widths for the automated checks are 375 px and 1280 px.
- Assumed: Celsius ↔ Fahrenheit is a firm boundary, and Kelvin is a non-goal rather than a later phase.
- Changed: PG2, PG3, A1 and A5 are now automated checks, per the gate. A3's staging review is also automated, so no sign-off depends on hand testing. The hallway test and the manual screen-reader pass are later work that blocks nothing.
- Changed: the run budget is now pilot $400, growth $1,500 and scale $4,000 a month, per the gate. These are list-price estimates that include shared clusters. This run pays none of it, and the earlier note saying $0 was wrong.
- Changed: I added the gate's reference values, display precision and input-handling rules to Goals, Assumptions, Business rules and Scope, and removed the matching open questions. Production and host logs are also settled for this run.
- Traded off: automated checks versus hand testing. Automated checks are repeatable on every pull request and need nobody's time, but they verify behaviour, not preference, and they catch only part of what a screen-reader user would. I followed the gate and kept hand testing as non-blocking later work.
- Traded off: an installable or offline version as a differentiator against search engines. I kept it as a non-goal to keep the first slice small. It feeds the differentiator question below.
- Open: Why would someone use this page instead of a search engine's inline answer: no ads, no tracking, offline use, speed?
- Open: Should a decimal comma ("37,5") or scientific notation ("1e2") be accepted as a number, or treated like letters and shown the message?
- Open: How often does the target person need this conversion, and what goes wrong today when they convert by hand? There is no evidence either way yet (E7).
- Open: If production is taken up in a later run (G6), should the host's access logs be turned off or anonymised there?