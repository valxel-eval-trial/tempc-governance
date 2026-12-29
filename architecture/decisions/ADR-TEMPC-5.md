---
id: ADR-TEMPC-5
title: convert is the product's provider, the component that owns its logic, and it
  is delivered as an in-browser ES module rat
status: accepted
date: '2026-12-29'
repos:
- valxel-eval/tempc-web
- valxel-eval/tempc-web
---
# ADR-TEMPC-5: convert is the product's provider, the component that owns its logic, and it is delivered as an in-browser ES module rat

## Context

Decided at product inception. See architecture/product-architecture.md.

## Decision

convert is the product's provider, the component that owns its logic, and it is delivered as an in-browser ES module rather than a networked service. It keeps the provider's responsibilities: a versioned contract (parse, cToF, fToC, format), its own tests and coverage, and sole ownership of the business rules. It drops the provider template's network endpoint, identity, mesh and replicas. It is built in src/convert/ with the library template's layout and bundled into web

## Alternatives

the provider template as an HTTP service, rejected in ADR-TEMPC-2; a library role, which leaves the product's logic without a provider; unnamed code inside web; a separate repo, which adds a repo and a pipeline for about 50 lines

## Consequences

the logic has a named owner and contract that the planner can split into its own tasks, delivered before web uses it; it costs $0 to run; it must stay free of DOM and network calls, which a lint rule enforces; contract changes follow VX-4 expand-then-contract even though the only caller today is web
