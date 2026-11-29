# Database rules

The database is TiDB Cloud Starter through the HTTP driver ([ADR 0003](../../explanation/adr/0003-database-choice.md)), changed only by Drizzle migrations ([ADR 0009](../../explanation/adr/0009-schema-migrations.md)), in two schemas ([ADR 0021](../../explanation/adr/0021-database-environments.md)). The tables themselves are in the [data model reference](../data-model.md).

## Connection

The connection URL is the `DATABASE_URL` Worker secret (`mysql://username:password@host/database`, from the TiDB Cloud console under Connect → Serverless Driver). It is never written in `wrangler.jsonc`.

```ts
import { connect } from "@tidbcloud/serverless";
import { drizzle } from "drizzle-orm/tidb-serverless";

const conn = connect({ url: env.DATABASE_URL });
const db = drizzle(conn);
```

Each query is an HTTPS request, so there is nothing to pool. For `wrangler dev`, put a `DATABASE_URL` that points at the `tometrove_staging` schema in `.dev.vars` (gitignored). There is no local MySQL.

## Naming

- Table names are singular, lowercase snake case (`user`, `wish`, `price_quote`).
- Column names are prefixed with their table name (`wish_is_monitored`, `user_github_id`); foreign keys keep the name of the referenced primary key (`user_id`).
- Booleans start with `is_` or `has_` after the prefix; datetimes end in `_at`, dates in `_date`.

## Types

- **Primary keys**: `BIGINT AUTO_RANDOM` for tables that grow with users, to avoid write hotspots in TiDB.
- **External IDs** are typed as their source types them: a numeric GitHub ID is a `BIGINT`, an OpenLibrary ID is a string.
- **Derived state is computed, not stored**, unless a measured performance need says otherwise.

## Dates and times

- Use `DATETIME` for every date-time column, never `TIMESTAMP` (it ends in 2038 and converts with the session time zone). Use `DATE` for calendar dates and `YEAR` for year-only values.
- Every value is in UTC and is **written by the application**. Do not use `NOW()`, `CURRENT_TIMESTAMP`, `DEFAULT CURRENT_TIMESTAMP` or `ON UPDATE CURRENT_TIMESTAMP`: their result depends on the session time zone, which the HTTP driver does not pin.
- Converting to the user's time zone is the job of the presentation layer. TiDB has no stored procedures or parameterized views, so it cannot do it per request.

## Character set and collation

- Every schema is created with `CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci`, stated explicitly: TiDB's implicit default is `utf8mb4_bin`, unlike MySQL 8.
- Tables and columns inherit it, so search is case- and accent-insensitive and uses indexes.
- A column that needs exact matching (an external identifier, a token, a hash) declares `COLLATE utf8mb4_bin` on itself; otherwise `OL387077A` and `ol387077a` are the same key.
- Under a unique index, `Molière` and `Moliere` collide; seeds and normalization must account for it.
- `utf8mb4_0900_ai_ci` is `NO PAD`: trailing spaces are significant, so trim values before inserting them.

## Migrations

```bash
npx drizzle-kit generate   # after changing src/db/schema.ts
npx drizzle-kit migrate    # applies over TCP to TIDB_DATABASE (default tometrove_staging)
```

`drizzle-kit` does not use `DATABASE_URL`: `drizzle.config.ts` reads `TIDB_HOST`, `TIDB_PORT`, `TIDB_USER` and `TIDB_PASSWORD`, and the schema from `TIDB_DATABASE`, which defaults to `tometrove_staging`. Set `TIDB_DATABASE=tometrove_production` only after the migration has been verified on staging.

- Review and, where needed, hand-edit the generated SQL before committing it; the edited file is the migration.
- Data (reference data, ontology, authors) ships as SQL migrations in the same sequence as the schema.
- Drizzle sends `DEFAULT` for omitted columns, which TiDB rejects on `AUTO_RANDOM` columns (error 1364). Every `AUTO_RANDOM` column must declare `.$defaultFn(() => sql\`NULL\`)`.
- Apply to `tometrove_staging` first; who applies production is in the [workflow rules](workflow.md#migrations).
