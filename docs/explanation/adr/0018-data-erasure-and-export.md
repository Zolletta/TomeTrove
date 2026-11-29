# ADR 0018: Synchronous physical account deletion and JSON export

- Status: Accepted
- Date: 2026-11-29

## Context

The [privacy policy](https://github.com/Zolletta/TomeTrove/blob/main/PRIVACY.md) promises that a user can delete their account and everything linked to it, and can download their data. The amount of data per user is small: a wish list, at most 5 monitored books ([ADR 0012](0012-scheduled-price-fetching.md)), their quotes, lists and alerts.

## Options

1. **Soft delete with a later purge.** Rejected: personal data would stay in the database during the retention window, against the privacy policy.
2. **Physical deletion in one synchronous transaction.** Chosen.
3. **Physical deletion through a queued job.** Rejected for now: resilient for large histories, but the user sees "pending" for data that fits in one transaction.

## Decision

Deleting an account physically deletes every row linked to the user in a single transaction, child tables first, then the user row; the session is then invalidated. Exporting returns all of the user's data as one JSON document. Shared catalog data (books, editions, authors, ontology) is not personal and is neither deleted nor exported.

The endpoints are in the [API endpoints reference](../../reference/api-endpoints.md); the tables in the [data model reference](../../reference/data-model.md).

## Consequences

- **Positive**: deletion is immediate and complete, as the privacy policy promises; no purge job; the export is one request.
- **Negative**: a deletion cannot be undone; a very large history could approach transaction limits, which would require switching to the queued option.
- **Neutral**: foreign keys with cascades can shorten the deletion to one statement where the schema defines them.
