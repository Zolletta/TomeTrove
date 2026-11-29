# ADR 0005: No book covers

- Status: Accepted
- Date: 2026-11-29

## Context

Book covers would make the UI richer, but they are binary assets with copyright, storage, proxying and memory concerns. Each edition already links to a store or publisher page that shows its cover.

## Options

1. **Hotlink the external cover URL.** Rejected: fragile, and it leaks visitors' requests to third parties.
2. **Mirror covers into R2 when a book is added.** Rejected: storage, an image pipeline and copyright questions for a cosmetic gain.
3. **Store covers as BLOBs in the database.** Rejected: an anti-pattern that wastes the free row storage.
4. **Store, reference and fetch nothing.** Chosen.

## Decision

TomeTrove does not store, reference or fetch cover images, and its UI shows no covers. The user sees a cover by following the edition's link to the store or publisher page.

## Consequences

- **Positive**: no storage cost, no image handling, no third-party requests from the UI, a simpler data model.
- **Negative**: book lists and pages are text-only.
- **Neutral**: the OpenLibrary and Google Books IDs already stored ([ADR 0004](0004-book-metadata-source.md)) would be enough to add covers later with a new ADR.
