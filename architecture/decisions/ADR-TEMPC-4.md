---
id: ADR-TEMPC-4
title: input is validated by a strict regex in convert, not by `<input type="number">`
  or Number()
status: accepted
date: '2026-12-29'
repos:
- valxel-eval/tempc-web
- valxel-eval/tempc-web
---
# ADR-TEMPC-4: input is validated by a strict regex in convert, not by `<input type="number">` or Number()

## Context

Decided at product inception. See architecture/product-architecture.md.

## Decision

input is validated by a strict regex in convert, not by `<input type="number">` or Number()

## Alternatives

type="number", which treats a lone minus and a decimal comma differently across browsers and empties its value on invalid input; parseFloat(), which accepts 12abc

## Consequences

behaviour is the same in every browser and is tested as pure functions; a decimal comma and 1e2 show "Enter a number" until the gate decides otherwise, and changing that is a one-line regex change plus tests
