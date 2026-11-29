# API rules

The API architecture is [ADR 0008](../../explanation/adr/0008-http-routing.md); the endpoint inventory is the [API endpoints reference](../api-endpoints.md).

## Routes

- Collections use plural prefixes (`/api/books`, `/api/wishes`); `GET /api/books/:id` returns one item.
- Singletons scoped to the signed-in user use singular prefixes without an ID (`/api/user/preferences`).
- Search is a query parameter on the list endpoint (`GET /api/books?q=hamlet`).
- Non-CRUD actions are `POST` to a sub-resource (`POST /api/editions/:id/prices`).
- Public endpoints live under `/api/public/`, plus the `GET /api/health` liveness probe; everything else under `/api/` requires the session ([ADR 0006](../../explanation/adr/0006-authentication-model.md)).
- User-scoped resources never take a user ID in the path.

## Sub-resources

Sub-resources identified by a natural key (for example a user's reading language) use `POST` to add (`409` if it is already present), `PATCH` to change and `DELETE` to remove, all addressed by the natural key.

## Responses

- A single resource is the JSON object itself; a created resource returns `201` with its body; a mutation with no body returns `204`.
- Collections return `{ "data": [...], "_links": { "self", "first", "prev", "next", "last" } }`.
- Percentages are integers from 0 to 100.

## Pagination

Every list endpoint uses cursor pagination. The cursor is opaque; the client passes `per_page` (default 20, max 100) and follows the `_links`, never building cursors itself. There is no total count. Changing `per_page` restarts from the first page.

## Errors

Errors are JSON: `{ "error": "<machine_code>", "message": "<human text>", "issues": [{ "field", "message" }] }`, with `issues` only for validation errors. The status matches the error: `400` validation, `401` unauthenticated, `404` not found (including unmatched routes, `not_found`), `409` conflict, `500` internal.
