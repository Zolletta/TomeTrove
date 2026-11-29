# Contributing to TomeTrove

Thanks for your interest in contributing. TomeTrove follows a **documentation-first** approach: the data model, ontology, UI design and ADRs are written before any code is implemented, so the architecture is settled on paper, where changes are cheap. Expect to update documentation first, then code.

## Where to read

| To…                                                          | Read                                                                                                                       |
|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| know how to plan, branch, commit and open a PR               | [Workflow rules](docs/reference/rules/workflow.md)                                                                         |
| write code, tests, migrations, endpoints or UI strings       | the [rules](docs/reference/rules/index.md): TypeScript, database, API, i18n                                                |
| write documentation or diagrams                              | [Documentation rules](docs/reference/rules/documentation.md) and [Mermaid rules](docs/reference/rules/mermaid.md)          |
| work with the Cloudflare runtime                             | [Cloudflare Workers](docs/contributor/cloudflare-workers.md)                                                               |
| run an automated review                                      | [Automated review](docs/contributor/auto-review.md)                                                                        |
| work on features and flows                                   | [Feature inventory](docs/contributor/ux/features.md) and [user journeys](docs/contributor/ux/user-journeys/index.md)       |
| understand the architecture                                  | [Architecture Decision Records](docs/explanation/adr/index.md)                                                             |

AI agents should also read [`AGENTS.md`](AGENTS.md), which links to the same pages.

## Learning TypeScript via PHP

TomeTrove is also a way to learn TypeScript ([ADR 0001](docs/explanation/adr/0001-typescript-as-primary-language.md)) for someone with long PHP and some Python experience. The approach is to map what PHP and Python already teach onto TypeScript, calling out where they diverge, rather than learning TypeScript from scratch. The architecture stays the familiar one: **data as DTOs, behaviour in service classes with injected dependencies**; what is new is the syntax and the type system.

| Concept              | PHP                              | Python                                                  | TypeScript                                                                                     |
|----------------------|----------------------------------|---------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Type declarations    | `function f(int $x): string`     | `def f(x: int) -> str`                                  | `function f(x: number): string`                                                                |
| Nullable             | `?int $x`                        | `int \| None`                                           | `number \| null` / `number \| undefined`                                                       |
| DTO (data)           | class with readonly props        | `@dataclass(frozen=True)`                               | `interface` with `readonly` fields + object literal                                            |
| Behaviour (service)  | class with injected deps         | class with injected deps                                | `class` with `constructor(private repo)`                                                       |
| Interface (contract) | `interface` + `implements`       | `ABC` (nominal) / `Protocol` (structural)               | `interface`, matched by shape; `implements` is optional                                        |
| Generics             | PHPStan `@template`              | `TypeVar` / `Generic[T]`                                | first-class `<T>`                                                                              |
| Async                | none (sync by default)           | `async def` / `await`                                   | `Promise` / `async`/`await`, pervasive in Workers                                              |
| Tests                | PHPUnit                          | pytest                                                  | Vitest (`describe` / `it` / `expect`)                                                          |
| Mocking              | Prophecy                         | `unittest.mock`                                         | Vitest `vi.fn()` / `vi.mock()`                                                                 |
| Static analysis      | PHPStan                          | mypy / pyright                                          | `tsc --noEmit`                                                                                 |
| Formatting, linting  | PHP CS Fixer                     | ruff                                                    | Biome                                                                                          |
| Runtime              | request-isolated, shared nothing | process-based                                           | V8 isolate, shared-nothing per request but persistent isolate                                  |

- **Structural typing is the biggest leap.** PHP types are nominal: a class is its name. TypeScript is purely structural: any object with the required fields matches an interface, with no `implements`. A database row is therefore already a typed object, with no hydration step. When two types have the same shape but different meanings, a phantom brand field (`readonly __brand: "Book"`) keeps them apart; reach for it only when shapes actually collide.
- **`this` is resolved at call time.** A method passed as a callback loses its object, which has no PHP equivalent; the fix is in the [method binding rule](docs/reference/rules/typescript.md#method-binding).
- **Async is everywhere.** Every I/O call in Workers is asynchronous; a forgotten `await` is a common bug the compiler does not always catch.
- **Start with classes if that is comfortable.** Moving the data layer to plain interfaces later, once hydration feels pointless, is itself a useful lesson.

## License

TomeTrove is licensed under the [MIT License](https://github.com/Zolletta/TomeTrove/blob/main/LICENSE). By contributing, you agree that your contributions will be licensed under the same terms. See also [`PRIVACY.md`](PRIVACY.md) for the user-facing privacy policy.
