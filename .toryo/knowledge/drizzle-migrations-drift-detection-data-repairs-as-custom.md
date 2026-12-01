---
id: c0c83927-2288-4552-a777-780c5cdb7c56
subject: "Drizzle migrations: drift detection, data repairs as custom migrations, UTC timestamps"
basis: ["command:grep folderMillis ~/.bun/install/cache/drizzle-orm@0.30.10@@@1/pg-core/dialect.js", "doc:docs/scratch-database.md", "doc:packages/database/drizzle/0019_repair-dangling-pr-activity-refs.sql"]
verified_at: 2026-12-01
anchors: ["packages/database/package.json", "packages/database/drizzle/meta/_journal.json", "packages/database/drizzle/0019_repair-dangling-pr-activity-refs.sql", "packages/database/schema/running.schema.ts", "docs/scratch-database.md"]
---

# Drizzle migrations: drift detection, data repairs as custom migrations, UTC timestamps

## The migrator trusts timestamps, not file contents

drizzle-orm's pg migrator runs a migration only when its journal `when`
(`folderMillis`) is newer than the last applied `created_at`; the stored hash is
never compared. Two consequences:

- Editing an already-applied `.sql` file in place is safe for production (it is
  skipped by timestamp) but changes what a fresh database gets.
- `drizzle-kit generate` diffs `schema/` against `meta/*_snapshot.json`, not
  against the SQL. If a snapshot already matches the schema while its `.sql` is
  missing DDL, generate no-ops and the gap stays hidden. Only a from-scratch
  `bun run db:migrate` exposes it; `drizzle-kit push` papers over it. The
  procedure is `docs/scratch-database.md`.

## One-off production data repairs

Ship them as drizzle custom migrations
(`bun run --cwd packages/database generate --custom --name=<slug>`), not
standalone scripts, so they are journaled and apply through `db:migrate`.
`0019_repair-dangling-pr-activity-refs.sql` is the example.

## Plain `timestamp` columns are UTC

Columns declared `timestamp(...)` without time zone and written by the app as
`Date` (e.g. `personal_records.updated_at`) hold UTC. A SQL `UPDATE` must set
`NOW() AT TIME ZONE 'UTC'`; bare `NOW()` stores Postgres server-local time.
