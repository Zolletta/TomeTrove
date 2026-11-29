# Workflow rules

## Issues and pull requests

- **One issue, one PR.** Every issue is delivered by exactly one pull request that closes it (`Closes #<number>`). If an issue turns out to need work from another issue first, reorder the issues; do not split the PR.
- **Plan before code.** Before implementing, write a concrete plan on the issue: the files to create or edit, schemas, signatures, edge cases and tests. Implementation starts only after a human approves it. Plan an issue only when work on it starts, not in advance.
- **Branch per issue.** Each issue has its own branch from `main`, named `<issue-number>-<slug>`. Nothing is committed directly to `main`; `main` changes only through approved PRs.
- **Verify locally.** Before opening the PR, run the checks in the [TypeScript rules](typescript.md#checks) and, for documentation, `mkdocs build --strict`.
- **Docs in the same PR.** A PR updates every document its change makes stale.

## Migrations

- Migrations are applied to `tometrove_staging` first ([ADR 0021](../../explanation/adr/0021-database-environments.md)).
- Devin applies migrations to `tometrove_staging` only. Veronica applies them to `tometrove_production`, after the PR is merged and before the deploy that needs them.

## ADRs

Write or rewrite an ADR only for an architecture choice: expensive to change, touching several parts of the system, with rejected alternatives. Coding conventions go into a rules page. See the [documentation rules](documentation.md#adrs).

## Commits

TomeTrove uses [semantic commit messages](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <description>

[optional body]

[optional footer]
```

| Type       | Purpose                                                   |
|------------|-----------------------------------------------------------|
| `feat`     | A new feature                                             |
| `fix`      | A bug fix                                                 |
| `docs`     | Documentation-only changes (ADRs, reference docs, guides) |
| `refactor` | Code changes that neither fix a bug nor add a feature     |
| `test`     | Adding or correcting tests                                |
| `chore`    | Build, tooling, dependencies, CI configuration            |
| `style`    | Formatting, linting, whitespace — no code logic change    |
| `perf`     | Performance improvement                                   |

- The optional scope names the area: `api`, `db`, `ontology`, `i18n`, `auth`, `frontend`, `logging`, etc. Example: `feat(api): add GET /api/books endpoint`.
- The description is lowercase, imperative and has no trailing period.
- The body explains *why*, not *what*.
- Breaking changes use `!` after the type or scope and a `BREAKING CHANGE:` footer.
- Squash commits before merging, so the history of `main` stays clean and semantic.
