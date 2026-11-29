# ADR 0003: TiDB Cloud Starter through the HTTP driver

- Status: Accepted
- Date: 2026-11-29

## Context

TomeTrove needs relational storage for users, books, editions, wishes, prices and the ontology. The author knows MySQL very well, and the learning effort should go into TypeScript, not into a new SQL dialect. Workers cannot keep TCP connections between requests, so the way the Worker reaches the database is part of the decision.

## Options

1. **Cloudflare D1 (SQLite).** A native binding with very low latency and no connection handling. Rejected: a new SQL dialect, and no built-in full-text or vector search.
2. **TiDB Cloud Starter through Hyperdrive and `mysql2`.** Hyperdrive pools TCP connections at the edge and caches reads. Rejected: one more binding, the `nodejs_compat` flag, a local MySQL server for `wrangler dev`, and a pooling layer the application does not need at its scale.
3. **TiDB Cloud Starter through the `@tidbcloud/serverless` HTTP driver, with Drizzle.** Each query is an HTTPS request, so nothing needs pooling; Drizzle has a dedicated `tidb-serverless` adapter.
4. **D1 now, TiDB later, behind an interface.** Rejected: an abstraction for a hypothetical swap, and the same database set up twice.

## Decision

The database is TiDB Cloud Starter (MySQL-compatible). The Worker reaches it through the [`@tidbcloud/serverless`](https://www.npmjs.com/package/@tidbcloud/serverless) HTTP driver with Drizzle (`drizzle-orm/tidb-serverless`), using a connection URL stored as the `DATABASE_URL` secret. There is no Hyperdrive binding.

Local development (`wrangler dev`) uses the same driver against the `tometrove_staging` schema ([ADR 0021](0021-database-environments.md)); there is no local MySQL. The schema and the data reach the database only through migrations ([ADR 0009](0009-schema-migrations.md)). How to connect and write queries is in the [database rules](../../reference/rules/database.md).

## Consequences

- **Positive**: the MySQL dialect keeps the cognitive load on TypeScript; no binding, no `nodejs_compat` and no local database server; the same code path runs locally, in tests against staging and in production; full-text and vector search are available if search needs them.
- **Negative**: every query is a network round trip, slower than D1; local development needs network access and a staging credential; the free tier throttles when the monthly Request Units are used up.
- **Neutral**: TiDB's implicit default collation differs from MySQL 8, so schemas declare it explicitly (see the [database rules](../../reference/rules/database.md)).
