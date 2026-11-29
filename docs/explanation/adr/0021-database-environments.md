# ADR 0021: Staging and production schemas in one instance

- Status: Accepted
- Date: 2026-11-29

## Context

Migrations ([ADR 0009](0009-schema-migrations.md)) must be tried before they reach real data, and local development needs a database ([ADR 0003](0003-database-choice.md)). TiDB Cloud Starter offers up to five free instances per organization and a limited number of branches.

## Options

1. **Two schemas, `tometrove_production` and `tometrove_staging`, in the existing instance.** One endpoint and one credential; environments differ only by database name. Chosen.
2. **Two separate instances.** Rejected: true isolation of storage and Request Units, at the cost of a second set of secrets for little gain at this scale.
3. **A long-lived branch as staging.** Rejected: branches are meant to be short-lived, and a permanent one would hold a branch slot indefinitely.

## Decision

The instance holds two schemas, `tometrove_production` and `tometrove_staging`, both created with an explicit character set and collation (see the [database rules](../../reference/rules/database.md)). `wrangler dev` and manual checks use staging; the deployed Worker uses production. Each environment selects its schema through its own `DATABASE_URL`.

Every migration is applied to staging first and to production only once it has been verified there. Who applies migrations to which environment is in the [workflow rules](../../reference/rules/workflow.md).

## Consequences

- **Positive**: one instance, one endpoint, one place to look; staging is always available for development and checks.
- **Negative**: staging and production share Request Units and storage, so heavy staging use counts against the free quota; a mistake in the connection URL can point at the wrong schema.
- **Neutral**: branches stay available for a future per-pull-request CI database, with its own ADR.
