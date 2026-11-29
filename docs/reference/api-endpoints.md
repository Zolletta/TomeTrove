# API endpoints

This is the canonical list of TomeTrove's REST API endpoints. For the routing architecture and response conventions, see [ADR 0008](../explanation/adr/0008-http-routing.md). For the frontend delivery model (multi-page app consuming these endpoints), see [ADR 0007](../explanation/adr/0007-frontend-delivery.md).

## Conventions

- **Plural route prefixes for collections**: `/api/books`, `/api/wishes`. `GET /api/books` lists; `GET /api/books/:id` returns one.
- **Singular route prefixes for singletons**: `/api/user/preferences` — scoped to the authenticated user, no `:id`.
- **Search is a query param on the list endpoint**: `GET /api/books?q=hamlet`. Same endpoint for listing and searching.
- **Mutation verbs**: `PATCH` for partial resource updates (e.g. updating one or more preference settings); `PUT` for complete resource replacement; `POST` for creates and sub-resource actions; `DELETE` for removal.
- **Non-CRUD actions are POST to a sub-resource**: `POST /api/editions/:id/prices` (on-demand fetch), `POST /api/wishes/import` (CSV import).
- **Child resources nested under their parent**: editions under books, price quotes under editions.
- **Cursor-based pagination** on all list endpoints, with HATEOAS `_links` (`self`, `first`, `prev`, `next`, `last`). No total count.
- **Auth** ([ADR 0006](../explanation/adr/0006-authentication-model.md)): all `/api/` endpoints require the `tometrove_session` cookie except `GET /api/health` (liveness probe) and the public endpoints under `/api/public/` (e.g. `GET /api/public/lists/:token`, the public share). The cookie is HTTP-only, `SameSite=Lax`, `Secure` over HTTPS, and holds an HS256 JWT set by the GitHub OAuth callback; it expires after 7 days. The JWT `sub` claim is the internal `user_id` as a decimal string (RFC 7519), parsed back to a number by the auth middleware; the `github_id` claim is the numeric GitHub user ID. The OAuth flow requests only the `read:user` scope. The `Authorization` header is not accepted and there is no development login. User-scoped resources are filtered to the authenticated user — no `:userId` in the path.

## Endpoints

### Authentication & user

| Route                   | Method | Purpose                                                                                                        | Auth | Source                                                         |
|-------------------------|--------|----------------------------------------------------------------------------------------------------------------|------|----------------------------------------------------------------|
| `/auth/github/login`    | GET    | Set the `oauth_state` cookie and redirect to GitHub (scope `read:user`)                                        | No   | —                                                              |
| `/auth/github/callback` | GET    | Validate `code` and `state` (UUID) with Zod (`400 validation_error`), check the state cookie, upsert the user by GitHub ID, set the `tometrove_session` cookie (7 days), redirect to `/` | No   | —                                                              |
| `/auth/logout`          | POST   | Clear the session cookie; `204 No Content`. Requests a cross-site page can send without CORS (form content types or no `Content-Type`) need `Sec-Fetch-Site: same-origin` or an `Origin` equal to `APP_URL`, else `403 forbidden` | No   | —                                                              |
| `/api/user/me`          | GET    | Current user: `{ user_id, user_github_id, preferences_completed }`; the IDs are numbers, no name or avatar   | Yes  | —                                                              |
| `/api/user`             | DELETE | Delete account and all associated data (physical deletion)                                                     | Yes  | [ADR 0018](../explanation/adr/0018-data-erasure-and-export.md) |
| `/api/user/export`      | GET    | Export user data as JSON download (`Content-Disposition: attachment`)                                          | Yes  | [ADR 0018](../explanation/adr/0018-data-erasure-and-export.md) |

### Health

| Route         | Method | Purpose                                                       | Auth | Source |
|---------------|--------|---------------------------------------------------------------|------|--------|
| `/api/health` | GET    | Liveness probe: `200 { "status": "ok" }`. Public by exception | No   | —      |

### Preferences

| Route                                 | Method | Purpose                                                            | Auth | Source                                              |
|---------------------------------------|--------|--------------------------------------------------------------------|------|-----------------------------------------------------|
| `/api/user/preferences`               | GET    | Get user preferences (currency, country, alert threshold, formats) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/user/preferences`               | PATCH  | Update user preferences (supports partial updates)                 | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/user/preferences/languages`     | GET    | List user's readable languages                                     | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/user/preferences/languages`     | POST   | Add a readable language                                            | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/user/preferences/languages/:id` | DELETE | Remove a readable language                                         | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

### Books

| Route            | Method | Purpose                                 | Auth | Source                                              |
|------------------|--------|-----------------------------------------|------|-----------------------------------------------------|
| `/api/books`     | GET    | List books (with optional `?q=` search) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/books`     | POST   | Create a book                           | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/books/:id` | GET    | Get one book                            | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/books/:id` | PUT    | Update a book                           | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/books/:id` | DELETE | Delete a book                           | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

### Editions

| Route                         | Method | Purpose                       | Auth | Source                                              |
|-------------------------------|--------|-------------------------------|------|-----------------------------------------------------|
| `/api/books/:bookId/editions` | GET    | List editions for a book      | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/books/:bookId/editions` | POST   | Add an edition to a book      | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/editions/:id`           | GET    | Get one edition (flat, by ID) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

### Prices

| Route                                      | Method | Purpose                                                                                                  | Auth | Source                                              |
|--------------------------------------------|--------|----------------------------------------------------------------------------------------------------------|------|-----------------------------------------------------|
| `/api/editions/:editionId/prices`          | GET    | List price quotes for an edition (recent)                                                                | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/editions/:editionId/prices`          | POST   | On-demand price fetch (1-hour cooldown, [ADR 0012](../explanation/adr/0012-scheduled-price-fetching.md)) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/editions/:editionId/prices/historic` | GET    | List historic price data (monthly min/max/mean from `price_quote_historic`)                              | Yes  | —                                                   |

### Authors

| Route              | Method | Purpose                                                                                                   | Auth | Source                                              |
|--------------------|--------|-----------------------------------------------------------------------------------------------------------|------|-----------------------------------------------------|
| `/api/authors`     | GET    | List/search authors (with `?q=`, min 3 chars — [ADR 0014](../explanation/adr/0014-data-normalization.md)) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/authors`     | POST   | Create an author (user-created, not in pre-loaded database)                                               | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/authors/:id` | GET    | Get one author                                                                                            | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/authors/:id` | PUT    | Update an author (e.g. fix name, add aliases)                                                             | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/authors/:id` | DELETE | Delete an author (only if no books reference it)                                                          | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

### Wishes

| Route                | Method | Purpose                                                                         | Auth | Source                                              |
|----------------------|--------|---------------------------------------------------------------------------------|------|-----------------------------------------------------|
| `/api/wishes`        | GET    | List user's wishes (supports `?q=` for search, `?monitored=true` for watchlist) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/wishes`        | POST   | Add a book to the wish list (creates wish + wish_edition rows)                  | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/wishes/:id`    | GET    | Get one wish (with acceptable editions and latest prices)                       | Yes  | —                                                   |
| `/api/wishes/:id`    | PATCH  | Update a wish (e.g. toggle `is_monitored` — elect/unwatch)                      | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/wishes/:id`    | DELETE | Remove a wish from the wish list                                                | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/wishes/import` | POST   | CSV import                                                                      | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

### Wish editions

Acceptable editions (alternatives) for a wish, tracked via the `wish_edition` junction table. See the [add-a-wish journey](../contributor/ux/user-journeys/add-a-wish.md) for the flows that create and replace these rows.

| Route                                 | Method | Purpose                                                                                   | Auth | Source |
|---------------------------------------|--------|-------------------------------------------------------------------------------------------|------|--------|
| `/api/wishes/:id/editions`            | GET    | List acceptable editions for a wish                                                       | Yes  | —      |
| `/api/wishes/:id/editions`            | POST   | Add an edition alternative to a wish                                                      | Yes  | —      |
| `/api/wishes/:id/editions/:editionId` | PUT    | Replace an edition (ISBN search finds a different edition for a book already in the list) | Yes  | —      |
| `/api/wishes/:id/editions/:editionId` | DELETE | Remove an edition alternative from a wish                                                 | Yes  | —      |

### Lists (shared wish lists)

Shared lists are materialized public subsets of the user's wishes — see [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md). Filters seed the list at creation; afterwards the owner adds or removes individual wishes. Removing a wish from the wish list automatically removes it from every shared list (cascade).

| Route                          | Method | Purpose                                                                                      | Auth | Source                                                          |
|--------------------------------|--------|----------------------------------------------------------------------------------------------|------|-----------------------------------------------------------------|
| `/api/lists`                   | GET    | List user's shared lists                                                                     | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md)             |
| `/api/lists`                   | POST   | Create a shared list (with filter criteria — seeds `list_item` rows)                         | Yes  | [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md) |
| `/api/lists/:id`               | GET    | Get one list (owner view, with items and filter config)                                      | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md)             |
| `/api/lists/:id`               | PATCH  | Rename a shared list (token and URL stay the same)                                           | Yes  | [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md) |
| `/api/lists/:id`               | DELETE | Delete/revoke a shared list                                                                  | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md)             |
| `/api/lists/:id/items`         | GET    | List the wishes in a shared list                                                             | Yes  | [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md) |
| `/api/lists/:id/items`         | POST   | Add a wish to a shared list (manual, beyond the original filter set)                         | Yes  | [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md) |
| `/api/lists/:id/items/:wishId` | DELETE | Remove a wish from a shared list (the underlying wish is unaffected)                         | Yes  | [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md) |
| `/api/public/lists/:token`            | GET    | Public list view (no auth — [ADR 0015](../explanation/adr/0015-public-wish-list-sharing.md)) | No   | [ADR 0008](../explanation/adr/0008-http-routing.md)             |

### Alerts (notifications)

| Route                  | Method | Purpose                                      | Auth | Source                                              |
|------------------------|--------|----------------------------------------------|------|-----------------------------------------------------|
| `/api/alerts`          | GET    | List alerts (supports `?unread=true` filter) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/alerts/:id`      | PATCH  | Mark one alert as read                       | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/alerts/read-all` | POST   | Mark all alerts as read                      | Yes  | —                                                   |

### Stores

| Route              | Method | Purpose                                                                  | Auth | Source                                              |
|--------------------|--------|--------------------------------------------------------------------------|------|-----------------------------------------------------|
| `/api/stores`      | GET    | List all stores                                                          | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/user/stores` | GET    | List stores applicable to the user (filtered by country/currency/format) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

### Reference data

| Route             | Method | Purpose                                                            | Auth | Source                                              |
|-------------------|--------|--------------------------------------------------------------------|------|-----------------------------------------------------|
| `/api/languages`  | GET    | List all languages (ISO 639-1)                                     | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/countries`  | GET    | List all countries (ISO 3166-1 alpha-2)                            | Yes  | —                                                   |
| `/api/currencies` | GET    | List all currencies (ISO 4217)                                     | Yes  | —                                                   |
| `/api/types`      | GET    | List the 9 ontology Types                                          | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/genres`     | GET    | List genres (optionally filtered by `?type_id=`)                   | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |
| `/api/ontology`   | GET    | List ontology nodes (optionally filtered by `?type_id=&genre_id=`) | Yes  | [ADR 0008](../explanation/adr/0008-http-routing.md) |

## Response conventions

- **Single resource**: the resource object as the JSON body.
- **Collections**: `{ "data": [...], "_links": { "self", "first", "prev", "next", "last" } }` — cursor-based pagination, HATEOAS links. No total count.
- **Errors**: `{ "error": "machine_code", "message": "Human-readable message", "issues": [{ "field": "field_name", "message": "reason" }] }` with matching HTTP status (400, 401, 404, 409, 500). The `issues` array is populated on 400 validation failures to detail field-level errors.
- **Empty mutations**: `204 No Content` for DELETE and PATCH without a body.
- **Created resources**: `201 Created` with the resource body.

## Open questions

- **Historic prices endpoint shape**: `GET /api/editions/:editionId/prices/historic` could return monthly aggregates only, or merge recent raw quotes with historic data. The wish-detail page needs both for its price history graph.
