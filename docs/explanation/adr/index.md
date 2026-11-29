# Architecture Decision Records

This directory holds TomeTrove's ADRs. Each ADR records one architecture choice: a decision that is expensive to change, touches several parts of the system and had real alternatives. It states the context, the options considered, the decision and its consequences, and links to the reference pages that hold the details. Coding conventions are not ADRs: they live in the [rules](../../reference/rules/index.md).

## Index

| ADR                                            | Title                                                         | Status   |
|------------------------------------------------|---------------------------------------------------------------|----------|
| [0001](0001-typescript-as-primary-language.md) | TypeScript (strict) as the only language                      | Accepted |
| [0002](0002-cloudflare-workers-runtime.md)     | Cloudflare Workers runtime                                    | Accepted |
| [0003](0003-database-choice.md)                | TiDB Cloud Starter through the HTTP driver                    | Accepted |
| [0004](0004-book-metadata-source.md)           | Book metadata from OpenLibrary and Google Books               | Accepted |
| [0005](0005-media-cover-storage.md)            | No book covers                                                | Accepted |
| [0006](0006-authentication-model.md)           | GitHub OAuth in the Worker with a signed session cookie       | Accepted |
| [0007](0007-frontend-delivery.md)              | Multi-page app with one mini-SPA per page                     | Accepted |
| [0008](0008-http-routing.md)                   | Hono REST JSON API                                            | Accepted |
| [0009](0009-schema-migrations.md)              | Drizzle migrations for schema and data                        | Accepted |
| [0010](0010-testing-strategy.md)               | Vitest in the Workers runtime, Biome and tsc                  | Accepted |
| [0011](0011-stores-worker.md)                  | One separate stores Worker                                    | Accepted |
| [0012](0012-scheduled-price-fetching.md)       | Hourly Cron and Queue price fetching                          | Accepted |
| [0013](0013-alert-delivery.md)                 | In-app alerts only                                            | Accepted |
| [0014](0014-data-normalization.md)             | Pre-loaded authors and deterministic normalization            | Accepted |
| [0015](0015-public-wish-list-sharing.md)       | Shared lists as a public subset of wishes                     | Accepted |
| [0016](0016-ontology-data-model.md)            | Ontology with Type and Genre as fields, deeper levels as tags | Accepted |
| [0017](0017-ontology-i18n.md)                  | One translation table for ontology labels                     | Accepted |
| [0018](0018-data-erasure-and-export.md)        | Synchronous physical account deletion and JSON export         | Accepted |
| [0019](0019-ui-string-i18n.md)                 | UI strings in one JSON file per language                      | Accepted |
| [0020](0020-logging-and-monitoring.md)         | Workers Logs plus a Logging Worker                            | Accepted |
| [0021](0021-database-environments.md)          | Staging and production schemas in one instance                | Accepted |

## Statuses

- **Proposed** — a decision is written but not yet accepted.
- **Accepted** — the decision is final and in force.

When a decision changes, its ADR is rewritten in place and stays `Accepted`; there are no superseded or amended ADRs, and the history stays in git.

## Format

```text
# ADR NNNN: Title

- Status: Proposed | Accepted
- Date: YYYY-MM-DD

## Context

Why does this decision need to be made? What constraints are in play?

## Options

The alternatives considered, each with the reason it was chosen or rejected.

## Decision

The chosen option, stated plainly, at the architecture level. Details go in the reference pages, linked from here.

## Consequences

What becomes easier, harder, or impossible because of this decision.
```
