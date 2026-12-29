---
id: TEMPC-INI-1
title: Thin working converter on dev
goal: GOAL-TEMPC-1
horizon: now
status: approved
budget_usd: 8.0
lanes:
- TEMPC
release_model: launch
scope: product
approved_by: elmpp
approved_at: '2026-12-29'
---
# TEMPC-INI-1: Thin working converter on dev

## Outcome

Moves GOAL-TEMPC-1, GOAL-TEMPC-2, GOAL-TEMPC-3. Comes after: none.

## Candidate features

- Conversion core (must): provides `parse`, `cToF`, `fToC` and `format` as pure functions, with the strict-regex validity rule, the absolute-zero check and one-decimal rounding (moves PG1) (builds convert)
- Live two-field page (must): shows labelled Celsius and Fahrenheit fields that call `convert` on every `input` event, with no form and no button, as the one end-to-end path from keystroke to result; a non-number result clears the other field (moves PG2) (builds web, convert)
- Reference and live-update tests (must): run the 20-pair Vitest table and the Playwright test that types each reference input key by key, on every pull request (moves PG1, PG2) (builds convert, web)
- Accessibility gate (must): runs axe-core and keyboard checks at 375 px and 1280 px on every pull request and fails on any WCAG 2.1 AA violation, unreachable control or unlabelled input (moves PG3) (builds web)
- Coverage gate (must): fails a pull request when repo-wide unit-test line coverage drops below 90%, per VX-11 (keeps PG1–PG3 checks trustworthy) (builds convert, web)
- AC-to-test map (must): lists every acceptance criterion with the automated test that covers it and fails CI on an unmapped criterion, per VX-5 (keeps PG1–PG3 traceable) (builds convert, web)
- Bundle-size check (must): fails a pull request when total transfer exceeds 150 KB gzipped, per NFR-2 (protects PG2's instant update on phones) (builds web)
- VX-8 scope record (must): drafts ADR-TEMPC-6, or an amendment to ADR-TEMPC-2, recording that VX-8 does not apply to the static page container, citing the gate's confirmation in the brief and NFR-9, for the architect and the gate to accept before the dev deploy (keeps PG1–PG3 deployable within the constitution) (builds web)
- Dev deploy with privacy headers (must): deploys the page to dev through OpenChoreo with the CSP (`connect-src 'none'`) and privacy headers and with the template's client telemetry removed (ADR-TEMPC-3), only once the VX-8 scope record is accepted (or the gate's fallback of JSON access logs with the gateway trace id and a tier-3 SLO is in place) and the hosting stop rule passes (keeps PG1–PG3 provable on a deployed build) (builds web)
