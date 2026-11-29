# Documentation rules

This page is the canonical reference for how to write and structure documentation in TomeTrove. For the other rules, see the [rules index](index.md).

## Framework

TomeTrove documentation follows the [Diátaxis framework](https://diataxis.fr/). Every page belongs to exactly one of four quadrants:

| Quadrant      | Directory           | Purpose                                                      | Audience                            |
|---------------|---------------------|--------------------------------------------------------------|-------------------------------------|
| Tutorials     | `docs/tutorials/`   | Learning-oriented, practical steps for newcomers             | Beginners                           |
| How-to guides | `docs/how-to/`      | Problem-oriented, steps to solve a specific problem          | Practitioners                       |
| Reference     | `docs/reference/`   | Information-oriented, technical description of the machinery | Users who need to look something up |
| Explanation   | `docs/explanation/` | Understanding-oriented, clarification and rationale          | Readers who want to understand why  |

If a page does not fit a quadrant, it probably belongs in `docs/contributor/` or `docs/reference/rules/` (meta-instructions for people working on TomeTrove, not product documentation). For a worked example of the framework in action, see the [ontology explanation](../../explanation/ontology/index.md) (Explanation) and the [ontology reference](../ontology/index.md) (Reference).

## Formatting rules

- **No artificial line breaks.** Each paragraph is a single line in the source. Let the renderer wrap. This keeps diffs clean and avoids hard wraps that break at different viewport widths.
- Fenced code blocks must have a language specifier (e.g. ` ```text `, ` ```ts `), never bare ` ``` `. This satisfies the MD040 lint rule and enables syntax highlighting.
- Use GitHub-flavored admonitions (` > [!NOTE] `, ` > [!WARNING] `, ` > [!TIP] `) for callouts, not blockquotes.
- Tables for structured comparisons; prose for narrative.

## Navigation

Every new page must be added to `docs/mkdocs.yml` under the correct quadrant section. The nav is the table of contents — an unlisted page is invisible to readers.

## ADRs

Architecture Decision Records live in `docs/explanation/adr/` and are numbered sequentially. An ADR records only an architecture choice: expensive to change, touching several parts of the system, with rejected alternatives. Each ADR has the sections Context, Options, Decision and Consequences, and links to the reference page that holds the details (names, columns, numbers, code). ADRs are rewritten in place when a decision changes; there are no superseded or amended ADRs, and the history stays in git. Coding conventions are rules pages, not ADRs. See the [ADR index](../../explanation/adr/index.md) for the current list.

## Cross-references

Use relative Markdown links (`[text](../ontology/index.md)`), not absolute paths. This keeps links working in local previews, GitHub renders, and the built site.
