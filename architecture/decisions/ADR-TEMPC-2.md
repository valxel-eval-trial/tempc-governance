---
id: ADR-TEMPC-2
title: the product has no backend service, BFF, event worker, Kafka, database or managed
  service. The static page is its only i
status: accepted
date: '2026-12-29'
repos:
- valxel-eval/tempc-web
- valxel-eval/tempc-web
---
# ADR-TEMPC-2: the product has no backend service, BFF, event worker, Kafka, database or managed service. The static page is its only i

## Context

Decided at product inception. See architecture/product-architecture.md.

## Decision

the product has no backend service, BFF, event worker, Kafka, database or managed service. The static page is its only internet-facing component in dev and staging. VX-16 and VX-17 don't apply because there are no records, identities or API

## Alternatives

a networked provider API that does the conversion, which breaks the brief's "no backend" and adds a network call per keystroke; a BFF in front of the static files to follow the letter of VX-17; S3 plus CloudFront hosting as a new managed service

## Consequences

nothing to authorise, audit or replay; no tokens in the browser because none exist; cost stays within $25; any later feature that adds a request with a body, an account or stored data must reopen this ADR and first add a BFF, VX-17 identities and VX-16 events
