---
name: mule4-connectors
description: Use when configuring or reviewing Mule 4 connectors (HTTP, Database, Salesforce, File, VM, JMS, etc.) — global config patterns, reconnection strategies, and pooling.
---

# Mule 4 Connector Configuration

## Global config over inline config

Connector configs (`http:request-config`, `db:config`, `salesforce:config`, etc.) should be declared once in a `global.xml` (or `global-config.xml`) file and referenced by `config-ref` from flows — not inlined per-flow. This centralizes credentials/hostnames and makes environment-specific overrides (via `.properties`/`.yaml`) straightforward.

```xml
<http:request-config name="orders-api-config" basePath="${orders.api.basePath}">
  <http:request-connection host="${orders.api.host}" port="${orders.api.port}" protocol="HTTPS"/>
</http:request-config>
```

## Reconnection strategy

Any outbound call to a system that can be transiently unavailable should declare a reconnection strategy — don't let a blip fail the whole transaction:

```xml
<reconnection>
  <reconnect frequency="3000" count="3"/>
</reconnection>
```

Use `reconnect-forever` only for non-critical, idempotent background polling — not for request/response flows, where it will hang the caller.

## Timeouts

Set explicit `responseTimeout` on `http:request` and equivalent timeout attributes on DB/JMS calls. Relying on the connector default (often very long) turns a downstream outage into a thread-pool exhaustion incident upstream.

## Pooling

- `db:config` — configure a connection pool (`poolingProfile`) sized to the expected concurrency; don't leave it unbounded.
- `http:request-config` — the default connection pool is usually fine; tune `maxConnections` only under measured load.

## Idempotency for retries

Before enabling reconnection or `until-successful` retry scopes around a write operation (POST/PUT to an external system), confirm the operation is idempotent or has an idempotency key — otherwise retries can double-create records.

## Secure properties

Never hardcode `username`, `password`, `clientSecret`, tokens, or connection strings. Reference `${secure::db.password}` backed by the Mule Secure Configuration Properties module, with the encryption key supplied at runtime (env var / secrets manager), not committed to the repo.
