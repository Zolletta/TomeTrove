# ADR 0015: Shared lists as a public subset of wishes

- Status: Accepted
- Date: 2026-11-29

## Context

Users want to share part of their wish list, for example a birthday list for family, with people who have no TomeTrove account. The link must not reveal the user's identity or be guessable, and the shared list must not show books the user has since removed from their wishes.

## Options

1. **Stored filters evaluated at render time.** Rejected: a single book cannot be added or removed by hand.
2. **A materialized subset of wishes, kept in sync.** Chosen.
3. **A copy made at share time.** Rejected: stale, and a deleted wish would stay public.

## Decision

A shared list is a named, materialized subset of the owner's wishes. Filters (types, genres, languages) are used only to seed the list when it is created; afterwards the owner adds and removes single wishes. Deleting a wish removes it from every list automatically, while removing a book from a list leaves the wish alone. A list may have an expiration date, after which it is deleted.

Each list has a random, unguessable token. The public page is `/list/{token}` and reads `GET /api/public/lists/:token` ([ADR 0008](0008-http-routing.md)), which needs no login and exposes no user identity. A visitor who is signed in can add single books to their own wishes; there is no list cloning. Table definitions are in the [data model reference](../../reference/data-model.md), the cleanup job in the [scheduled flows reference](../../reference/scheduled-flows.md).

## Consequences

- **Positive**: the owner edits a list the same way as the wish list; deletions propagate; links reveal nothing about the owner.
- **Negative**: anyone with the link can see the list; a leaked link must be revoked by deleting the list.
- **Neutral**: the seeding filters are kept on the list for reference, not for rendering.
