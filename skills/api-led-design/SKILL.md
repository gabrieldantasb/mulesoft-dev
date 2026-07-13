---
name: api-led-design
description: Use when designing new APIs, RAML/OAS specs, or deciding which architectural layer (Experience/Process/System) a new Mule API or flow belongs in.
---

# API-Led Connectivity Design

MuleSoft's standard architecture splits APIs into three layers. When designing a new API or reviewing where logic belongs, classify it correctly:

## System APIs
- Wrap a single backend system (SAP, Salesforce, a database, a legacy SOAP service) with a stable, canonical interface.
- No business logic, no orchestration across multiple systems, no channel-specific formatting.
- Should be reusable by many Process APIs without modification.

## Process APIs
- Orchestrate one or more System APIs to implement a business process/capability ("create order," "get customer 360").
- This is where cross-system business logic, sequencing, and data aggregation belongs.
- Should not talk directly to backend systems — always through a System API.

## Experience APIs
- Shaped for a specific consumer (mobile app, web front end, partner) — payload shape, pagination, and field selection tailored to that channel.
- Delegates business logic to Process APIs; should mostly be a thin adaptation layer.
- Multiple Experience APIs can front the same Process API for different channels.

## Red flags when reviewing

- A System API making decisions based on caller identity or channel → likely misplaced Process/Experience logic.
- An Experience API calling a backend system directly, bypassing Process/System layers → breaks reusability, duplicates logic across channels.
- A Process API with hardcoded, channel-specific field names or formatting → belongs in Experience instead.

## Spec-first workflow

1. Design the contract first in RAML or OAS (`.raml` / `openapi.yaml`) before implementation — this is what API-led connectivity assumes.
2. Publish/version the spec in Anypoint Exchange (or the project's spec repo) so consumers can review before the implementation is built.
3. Use examples in the spec (`example:` / `examples:`) for every operation — they double as contract tests and documentation.
4. Version via the URI (`/v1/orders`) or header, consistent with what the rest of the org already does — don't introduce a new versioning scheme for one API.
