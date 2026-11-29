# ADR 0016: Ontology with Type and Genre as fields, deeper levels as tags

- Status: Accepted
- Date: 2026-11-29

## Context

TomeTrove classifies books with its own ontology: 9 editorial Types, genres within each Type, and deeper descriptive levels (see the [ontology explanation](../ontology/index.md)). Type and Genre are always present and drive filtering, shared-list seeding and genre mapping from metadata. The deeper levels are numerous, optional and vary per Type.

## Options

1. **Every level as a fixed column.** Rejected: the depth and the vocabulary vary per Type.
2. **Every level, Type and Genre included, as generic tags.** Rejected: the two levels every book has would lose their constraints and simple filtering.
3. **Type and Genre as fields on the book, deeper levels as a tree of tags.** Chosen.

## Decision

Every book has exactly one Type and one Genre, stored as foreign keys. Types are a closed list seeded by migration. Genres are shared across Types (Fiction and Comics can both have Mystery); the valid Type–Genre pairs are listed in a junction table, and a book's pair must be one of them. All deeper levels are entries of one tree-shaped ontology table attached to books as tags, with flags for open and placeholder vocabularies. The ontology content is shipped as migrations ([ADR 0009](0009-schema-migrations.md)); labels are translated as described in [ADR 0017](0017-ontology-i18n.md).

Table and column definitions are in the [data model reference](../../reference/data-model.md); the vocabulary is in the [ontology reference](../../reference/ontology/index.md).

## Consequences

- **Positive**: the two always-present levels are enforced by the schema and cheap to filter; the deeper vocabulary can grow without schema changes.
- **Negative**: tree queries on the tag table are more complex than column filters; changes to the vocabulary need a migration.
- **Neutral**: the mapping from external subjects to Genre lives in the [ontology mappings](../../reference/ontology/ontology-mappings.md).
