---
id: TEMPC-INI-2
title: Complete input rules and staging sign-off
goal: GOAL-TEMPC-1
horizon: next
status: approved
budget_usd: 11.0
lanes:
- TEMPC
release_model: each
scope: product
approved_by: elmpp
approved_at: '2026-12-29'
---
# TEMPC-INI-2: Complete input rules and staging sign-off

## Outcome

Moves GOAL-TEMPC-1, GOAL-TEMPC-2, GOAL-TEMPC-3. Comes after: TEMPC-INI-1.

## Candidate features

- Empty-input handling: shows no result and no message for empty input, a lone minus, `.` and `-.` (moves PG1: no wrong number is shown) (builds convert, web)
- Invalid-input messages: shows "Enter a number" for letters, a comma or an exponent, and "Below absolute zero" for values strictly below −273.15 °C / −459.67 °F, in a polite live region, with `aria-invalid` on the field (moves PG1, PG3) (builds convert, web)
- Error fallback: catches a throw in `convert`, clears the other field and shows "Enter a number", so no stale or partial value appears (moves PG1) (builds web)
- Edge-case test matrix: covers empty, lone minus, letters, below and exactly at absolute zero, decimals, negatives, `-0.0`, `37,5`, `1e2` and a thrown error, in Vitest and Playwright (moves PG1, PG3) (builds convert, web)
- Staging release: promotes the same image to staging through the INI-1 pipeline, only if the hosting stop rule passes again (moves PG1–PG3 to their staging sign-off point) (builds web)
- Staging sign-off checks: rerun the reference, live-update, axe and keyboard checks against the staging URL before sign-off (moves PG1, PG2, PG3) (builds web, convert)
- Staging privacy check: confirms 0 requests after load and 0 cookies, localStorage, sessionStorage or IndexedDB entries on the staging URL (A3) (keeps the brief's privacy rules provable) (builds web)
