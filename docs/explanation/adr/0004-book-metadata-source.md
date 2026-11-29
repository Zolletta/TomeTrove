# ADR 0004: Book metadata from OpenLibrary and Google Books

- Status: Accepted
- Date: 2026-11-29

## Context

Adding a book needs bibliographic data: titles, authors, language, ISBN, publisher, edition details and subjects that can be mapped to a genre. Typing every field by hand is slow and error-prone, especially for CSV imports. This ADR covers only bibliographic metadata; store prices are covered by [ADR 0011](0011-stores-worker.md) and [ADR 0012](0012-scheduled-price-fetching.md).

The two free sources have different strengths. [OpenLibrary](https://openlibrary.org/developers/api) needs no key and groups editions under works, which matches TomeTrove's book and edition model, but its community-edited data varies in quality. [Google Books](https://developers.google.com/books) needs an API key and has broader, cleaner coverage of recent and non-English editions, but has no work/edition grouping.

## Options

1. **Manual entry only.** Rejected: the worst experience, especially for imports.
2. **One external lookup with no manual correction.** Rejected: community-edited data needs correcting.
3. **Both sources queried in parallel and merged.** Rejected for now: twice the calls and a merge step, for little gain over a fallback.
4. **Both sources behind one interface, tried in a configured order, with manual override.** Chosen.

## Decision

Book metadata comes from OpenLibrary and Google Books behind a single metadata-source interface. The sources are tried in a configured order: OpenLibrary first for now, Google Books as the fallback for missing results or missing fields. Changing the order is a one-line configuration change, not a code change. The user reviews and can edit every field before saving.

Subjects and categories from either source go through the [ontology mappings](../../reference/ontology/ontology-mappings.md) to suggest a genre; when nothing maps, the genre is left for the user. Author names are matched against the pre-loaded author table ([ADR 0014](0014-data-normalization.md)).

## Consequences

- **Positive**: most fields are pre-filled; no paid dependency; a source can be added, removed or reordered without touching the callers.
- **Negative**: two external APIs with their own rate limits and quirks; Google Books needs an API key secret; results still need human review.
- **Neutral**: the external IDs from both sources are stored on books, editions and authors (see the [data model reference](../../reference/data-model.md)), so records can be refreshed later.
