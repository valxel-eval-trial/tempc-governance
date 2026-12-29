---
id: ADR-TEMPC-1
title: create one repo, valxel-eval/tempc-web, from the platform's web template, holding
  both web (consumer) and convert (provi
status: accepted
date: '2026-12-29'
repos:
- valxel-eval/tempc-web
- valxel-eval/tempc-web
---
# ADR-TEMPC-1: create one repo, valxel-eval/tempc-web, from the platform's web template, holding both web (consumer) and convert (provi

## Context

Decided at product inception. See architecture/product-architecture.md.

## Decision

create one repo, valxel-eval/tempc-web, from the platform's web template, holding both web (consumer) and convert (provider, delivered as an in-browser module, ADR-TEMPC-5)

## Alternatives

a separate repo for convert; a hand-rolled page outside the template

## Consequences

one repo, one pipeline and one coverage gate; other products can't reuse convert until it is extracted, which is cheap because it is pure functions; any template features that phone home are removed, see ADR-TEMPC-3
