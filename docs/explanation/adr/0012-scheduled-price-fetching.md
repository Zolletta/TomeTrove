# ADR 0012: Hourly Cron and Queue price fetching

- Status: Accepted
- Date: 2026-11-29

## Context

Prices of monitored books must be checked regularly without bursts against the stores and within the Workers limits on cron wall time, subrequests and CPU. Users also want a fresh price on demand. Price history grows quickly, so it must be compacted.

## Options

1. **One daily cron fetching everything.** Rejected: a burst against every store and a risk of hitting the cron wall-time limit.
2. **A daily cron that enqueues everything.** Rejected: spreads the work across consumers, but every store still gets all requests at the same time of day.
3. **Cloudflare Workflows.** Rejected for now: durable, but more machinery than the current scale needs.
4. **An hourly cron that selects only the users assigned to that hour and enqueues their work.** Chosen.

## Decision

An hourly Cron Trigger selects the users whose fetch hour is the current hour. Each user is assigned an hour when they first monitor a book, so the load is spread over the day. For each of their monitored wishes and each store relevant to them ([ADR 0011](0011-stores-worker.md)), the cron enqueues a job on a Cloudflare Queue. Queue consumers fetch the price, store the quote, compare it with the baseline and create alerts ([ADR 0013](0013-alert-delivery.md)). Failures are retried by the Queue.

- **Watchlist**: a user monitors at most 5 books. Monitoring a book fetches its prices immediately and records them as the baseline.
- **On demand**: a user can ask for fresh prices; a recent successful quote is reused instead of calling the store again.
- **Consolidation**: at month end, daily quotes are consolidated into a monthly history, and old baselines are refreshed from it.

The numbers (cooldown, alert threshold default, baseline refresh age, retention) and the step-by-step flows are in the [scheduled flows reference](../../reference/scheduled-flows.md).

## Consequences

- **Positive**: store load spread over 24 hours; each cron tick stays short; retries come from the Queue; the watchlist cap bounds the cost per user.
- **Negative**: a user's prices are checked once a day, not continuously; the 5-book cap limits power users; Queues and cron add moving parts to test.
- **Neutral**: moving to Workflows later would keep the same selection and job model.
