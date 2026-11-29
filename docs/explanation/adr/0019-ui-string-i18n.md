# ADR 0019: UI strings in one JSON file per language

- Status: Accepted
- Date: 2026-11-29

## Context

Buttons, labels, messages and page titles must be translatable. Unlike ontology labels ([ADR 0017](0017-ontology-i18n.md)), UI strings change together with the code, are needed on every page and never need SQL. Translations may be partial.

## Options

1. **One JSON file per language, keyed by a stable string ID.** Chosen.
2. **The ontology `translation` table.** Rejected: a database round trip for strings that belong to the code.
3. **gettext `.po` files.** Rejected: an extract-and-merge workflow that is heavy for a small project.
4. **TypeScript objects.** Rejected: less friendly for translators, and a syntax error breaks the build.

## Decision

UI strings live in version-controlled JSON files, one per language (`src/i18n/{lang}/ui.json`), keyed by stable, dot-separated string IDs. English is canonical and the fallback for missing keys. The files ship with the code and are loaded into memory; they never touch the database.

The key conventions are in the [i18n rules](../../reference/rules/i18n.md).

## Consequences

- **Positive**: no runtime database cost; strings change in the same PR as the code; a new language is a new file; partial translations work.
- **Negative**: translations change only on deploy; renaming a key touches every language file.
- **Neutral**: types can later be generated from the English file without changing the format.
