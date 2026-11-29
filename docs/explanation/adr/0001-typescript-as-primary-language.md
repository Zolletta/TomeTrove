# ADR 0001: TypeScript (strict) as the only language

- Status: Accepted
- Date: 2026-11-29

## Context

The main goal of TomeTrove is learning TypeScript. The author has long PHP experience, some Python, and knows modern JavaScript syntax from ES6. The code must therefore exercise real TypeScript idioms rather than hide them behind `any`. The target runtime is Cloudflare Workers ([ADR 0002](0002-cloudflare-workers-runtime.md)), where TypeScript is the default language.

## Options

1. **TypeScript in strict mode.** The type system does real teaching work, and Workers tooling (`wrangler types`) is TypeScript-native.
2. **JavaScript.** Rejected: it defeats the learning goal and loses the typed bindings.
3. **TypeScript with a loose configuration.** Rejected: implicit `any` and unchecked `null` hide exactly the concepts the project wants to learn.

## Decision

TypeScript in strict mode is the only language of the application. Every source file is `.ts`, and `tsc --noEmit` must pass. `any` is allowed only where it is explicitly justified in a comment. The coding conventions live in the [TypeScript rules](../../reference/rules/typescript.md); the PHP-to-TypeScript learning approach is described in [`CONTRIBUTING.md`](https://github.com/Zolletta/TomeTrove/blob/main/CONTRIBUTING.md).

The Python tools under `assets/db/tools/` are offline data-preparation scripts, not part of the application.

## Consequences

- **Positive**: structural typing, generics and typed bindings are learned hands-on; refactoring and autocompletion are reliable.
- **Negative**: a steeper start than plain JavaScript; community snippets written in JavaScript must be translated.
- **Neutral**: the create-cloudflare scaffolding is already TypeScript, so no tooling migration is needed.
