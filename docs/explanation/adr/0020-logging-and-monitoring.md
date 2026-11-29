# ADR 0020: Workers Logs plus a Logging Worker

- Status: Accepted
- Date: 2026-11-29

## Context

Scheduled jobs, queue consumers and API errors must be observable long enough to answer "did last night's fetch run?" and to join events with application data. Workers Logs keep only a few days and cannot be queried with SQL. Logging must not slow down requests and must not record user activity.

## Options

1. **Workers Logs only.** Rejected: short retention and no SQL.
2. **Workers Logs plus a Logging Worker that writes to a `log` table in TiDB.** Chosen.
3. **An external service (Sentry, Logtail).** Rejected: a second place to look and an external dependency.
4. **Workers Logs plus Sentry for errors.** Rejected: two places to look.
5. **Logging to D1 or KV.** Rejected: D1 competes with data limits, KV cannot be queried.

## Decision

Access-level logging is Workers Logs, always on, which also catches `console` output as a fallback. Application events (job lifecycle, API errors, operational metrics) are sent fire-and-forget from the main Worker to a separate Logging Worker, which batches them into a `log` table in TiDB and deletes old rows on a schedule. User activity and personal data are never logged.

The `log` table is in the [data model reference](../../reference/data-model.md#log); the events and the retention job are in the [scheduled flows reference](../../reference/scheduled-flows.md).

## Consequences

- **Positive**: one database to query; events can be joined with application data; requests never wait for logging.
- **Negative**: a second Worker to deploy; an event is lost if the Logging Worker is down (Workers Logs remains as fallback); log rows consume database storage.
- **Neutral**: alerting on log events can be added later on top of the same table.
