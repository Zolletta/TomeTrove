# ADR 0008: Hono REST JSON API

- Status: Accepted
- Date: 2026-11-29

## Context

The pages consume one REST API and nothing else ([ADR 0007](0007-frontend-delivery.md)): no server-side rendering and no backend-for-frontend layer. The API is therefore the whole contract between frontend and backend, so it must be complete and consistent enough for generic client code. Most endpoints belong to the signed-in user ([ADR 0006](0006-authentication-model.md)); a few, such as shared lists ([ADR 0015](0015-public-wish-list-sharing.md)), are public. The router must be TypeScript-first and run on Workers.

## Options

1. **[Hono](https://hono.dev/).** The de-facto Workers router: TypeScript-first, tiny, with route groups and a middleware chain. Chosen.
2. **[itty-router](https://itty.dev/).** Rejected: smaller ecosystem and no built-in route groups.
3. **Hand-written `URL` switching.** Rejected: too much boilerplate for dozens of routes.

## Decision

The API is a Hono application that serves REST JSON under `/api/`. Each business object has its own route module. Authentication is a middleware applied to every `/api/` route; user-scoped resources take the user from the session, never from the path. Public endpoints live under `/api/public/`, where the auth middleware is not applied. Request input is validated at the route boundary with Zod before it reaches a service.

Response shapes, errors, pagination and verb conventions are in the [API rules](../../reference/rules/api.md); the endpoint inventory is the [API endpoints reference](../../reference/api-endpoints.md).

## Consequences

- **Positive**: one predictable contract for all pages; auth, validation, errors and logging are handled once in middleware; the public surface is visible from the path prefix.
- **Negative**: a dependency on Hono; the API must anticipate everything the pages need, because there is no other channel.
- **Neutral**: the number of route modules grows with the number of business objects, each small and self-contained.
