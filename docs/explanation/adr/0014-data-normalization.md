# ADR 0014: Pre-loaded authors and deterministic normalization

- Status: Accepted
- Date: 2026-11-29

## Context

Author names arrive in many spellings, scripts and transliterations, from manual entry, CSV imports and metadata lookups ([ADR 0004](0004-book-metadata-source.md)). Without normalization the same author becomes several rows, and searches and shared lists break. Matching must be fast, predictable and cheap.

## Options

1. **Manual review only.** Rejected: the worst experience for large imports.
2. **Rules only.** A pre-loaded author table, autocomplete for manual entry, aliases and edit-distance matching for imports. Deterministic and cheap, but blind to distant misspellings.
3. **AI-assisted matching with user confirmation.** Rejected for now: latency and cost for edge cases.
4. **Rules now, AI possibly later.** Chosen.

## Decision

Authors are pre-loaded from Wikidata, with their aliases, and shipped as migrations ([ADR 0009](0009-schema-migrations.md)). Manual entry picks authors through autocomplete on names and aliases, so the user normalizes as they type. CSV imports and metadata lookups match exactly first, then by edit distance within a surname prefix; ambiguous or unmatched names are resolved by the user, one at a time. An AI second pass may be added later for the names the rules cannot match.

The harvest, the matching steps and the thresholds are in the [author normalization reference](../../reference/author-normalization.md).

## Consequences

- **Positive**: deterministic, explainable matches; no external call at match time; most authors exist before any user adds a book.
- **Negative**: the seed must be regenerated and shipped as a new migration to grow; distant misspellings still need the user.
- **Neutral**: accent-insensitive collation helps matching but also merges names that differ only by accents (see the [database rules](../../reference/rules/database.md)).
