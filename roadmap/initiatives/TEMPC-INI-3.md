---
id: TEMPC-INI-3
title: Gate-decided refinements
goal: GOAL-TEMPC-1
horizon: later
status: approved
budget_usd: 5.0
lanes:
- TEMPC
release_model: each
scope: product
approved_by: elmpp
approved_at: '2026-12-29'
---
# TEMPC-INI-3: Gate-decided refinements

## Outcome

Moves GOAL-TEMPC-1, GOAL-TEMPC-2, GOAL-TEMPC-3. Comes after: TEMPC-INI-2.

## Candidate features

- Decimal comma and exponent decision: applies the gate's decision as a one-line regex change plus tests that either accepts `37,5` and `1e2` or keeps rejecting them (moves PG1 for those inputs) (builds convert)
- Fixes from human checks: fixes what a manual screen-reader pass and the discovery sessions find in live update and announcements (moves PG3 and PG2 beyond what automated checks catch) (builds web)
