# ADR 0017: One translation table for ontology labels

- Status: Accepted
- Date: 2026-11-29

## Context

Ontology labels (Types, Genres and the deeper tags, [ADR 0016](0016-ontology-data-model.md)) are shown in the user's language. They are data, shipped by migration, and many languages will be only partly translated. UI strings are a separate concern ([ADR 0019](0019-ui-string-i18n.md)).

## Options

1. **One `translation` table keyed by entity and language.** Chosen.
2. **One translated column per language on each table.** Rejected: a schema change for every new language.
3. **A translation table per entity table.** Rejected: three tables with the same shape and the same lookup code.
4. **Translations in files.** Rejected: ontology labels are joined and searched in SQL.

## Decision

All ontology labels are translated in one `translation` table that references the translated entity (its table and primary key) and a language. English is the canonical label and the fallback: when a translation is missing, the English label is shown. Translations reach the database through migrations ([ADR 0009](0009-schema-migrations.md)).

The table definition is in the [data model reference](../../reference/data-model.md#translation).

## Consequences

- **Positive**: a new language is data, not schema; one lookup for every ontology entity; partial translations work.
- **Negative**: the polymorphic reference cannot be a foreign key, so integrity is enforced by the application and tests.
- **Neutral**: the same table could hold other translated data later, with a new ADR.
