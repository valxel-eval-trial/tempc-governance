---
id: ADR-TEMPC-3
title: 'privacy is enforced in the page''s headers, not only by tests: a strict CSP
  with `connect-src ''none''`, no cookies, no ser'
status: accepted
date: '2026-12-29'
repos:
- valxel-eval/tempc-web
- valxel-eval/tempc-web
---
# ADR-TEMPC-3: privacy is enforced in the page's headers, not only by tests: a strict CSP with `connect-src 'none'`, no cookies, no ser

## Context

Decided at product inception. See architecture/product-architecture.md.

## Decision

privacy is enforced in the page's headers, not only by tests: a strict CSP with `connect-src 'none'`, no cookies, no service worker, and the template's analytics, error reporting and OpenTelemetry browser exporters removed

## Alternatives

rely on the Playwright checks alone; keep the template's client telemetry but point it at nothing

## Consequences

a future change that adds a network call fails in the browser, not only in CI; client-side errors in staging show up only in the CI and staging checks, which is accepted at tier 3
