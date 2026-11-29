# ADR 0010: Vitest in the Workers runtime, Biome and tsc

- Status: Accepted
- Date: 2026-11-29

## Context

The author comes from PHPUnit, Prophecy, PHPStan and PHP CS Fixer. The TypeScript toolchain should map onto that model so the loop of writing a test, seeing type errors and fixing them stays tight. Tests should run in the same runtime as production, not in Node.js.

## Options

1. **Vitest with `@cloudflare/vitest-plugin`, Biome and `tsc --noEmit`.** Tests run inside `workerd`, mocking is built in, one tool formats and lints, and the compiler is the static analyser. Chosen.
2. **Bun test with Biome.** Rejected: no Workers runtime integration.
3. **`node:test` with ESLint and Prettier.** Rejected: no Workers awareness and a two-tool lint stack.
4. **Vitest with ESLint and Prettier.** Rejected: more configuration and dependencies than Biome for the same result.

## Decision

Tests use [Vitest](https://vitest.dev/) with `@cloudflare/vitest-plugin`, so they run in the Workers runtime with real bindings. Mocking uses Vitest's built-in `vi.fn()` and `vi.mock()`, and outbound HTTP is mocked declaratively. `tsc --noEmit` is the static analysis step and [Biome](https://biomejs.dev/) is the only formatter and linter. CI runs all three on every push and pull request.

The PHP-to-TypeScript tool mapping is in [`CONTRIBUTING.md`](https://github.com/Zolletta/TomeTrove/blob/main/CONTRIBUTING.md); the commands and test conventions are in the [TypeScript rules](../../reference/rules/typescript.md).

## Consequences

- **Positive**: tests exercise the real runtime; one test runner, one linter, one type checker, each matching a PHP tool the author knows.
- **Negative**: database tests need either an in-memory repository or the staging schema, because TiDB cannot run inside the test runtime.
- **Neutral**: Biome is younger than ESLint, but covers what TomeTrove needs.
