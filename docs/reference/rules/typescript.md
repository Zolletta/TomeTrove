# TypeScript rules

The language choice is [ADR 0001](../../explanation/adr/0001-typescript-as-primary-language.md); the test tooling is [ADR 0010](../../explanation/adr/0010-testing-strategy.md).

## Checks

Run these before every commit; the `Code tests` GitHub workflow runs the same commands on every push and pull request that touches code:

```bash
npm test           # vitest run, inside workerd via @cloudflare/vitest-plugin
npm run typecheck  # tsc --noEmit for src/ and test/
npm run lint       # biome check
```

`npx biome check --write` formats and fixes in place. After changing bindings in `wrangler.jsonc`, regenerate the binding types with `npx wrangler types`.

## Strictness

`tsc` runs in strict mode. `any` is allowed only with a comment that explains why.

## Method binding

In TypeScript, `this` is resolved at call time: a method passed as a bare callback loses its object. Service class methods are therefore **arrow function properties**, bound once at construction:

```ts
class BookService {
    constructor(private repo: BookRepository) {}

    markAsRead = async (book: Book): Promise<Book> => {
        return this.repo.save({ ...book, status: "read" });
    };
}
```

Route handlers are **anonymous arrow wrappers** that call service methods, the idiomatic Hono pattern:

```ts
router.get("/books/:id/read", async (c) => {
    await service.markAsRead(c.req.param("id"));
});
```

Do not use `.bind()`, neither at call sites (easy to forget) nor in constructors (it leaves a shadowed, unused prototype method).

## Input validation

Every request body and query string is validated at the route boundary with a [Zod](https://zod.dev/) schema through [`@hono/zod-validator`](https://github.com/honojs/middleware/tree/main/packages/zod-validator), and only `c.req.valid(...)` is passed to services. Invalid input returns the standard `400` error described in the [API rules](api.md#errors).

## Tests

- Tests live in `test/` as `*.spec.ts` and run in the Workers runtime.
- Mock with Vitest's `vi.fn()` and `vi.mock()`; mock outbound HTTP (GitHub, OpenLibrary, Google Books, stores) declaratively.
- In CI, database access goes through in-memory repositories; queries that need real TiDB are checked manually against `tometrove_staging`.
