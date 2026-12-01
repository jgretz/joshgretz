---
id: 44c23cd2-aefa-4a33-b613-15df3ad81596
subject: "Verifying apps/api and packages: commands and drizzle where-clause assertions"
basis: ["doc:package.json", "doc:apps/api/package.json", "test:packages/running/tests/deleteActivityByStravaId.test.ts"]
verified_at: 2026-12-01
anchors: ["package.json", "apps/api/package.json", "apps/api/tsconfig.json", ".prettierrc", "packages/running/tests/deleteActivityByStravaId.test.ts"]
---

# Verifying apps/api and packages: commands and drizzle where-clause assertions

## Commands

`apps/api` has no working scripts of its own (its `test` is the npm stub that
exits 1). From the repo root:

- Typecheck: `bun run typecheck:api` (`tsc --noEmit -p apps/api/tsconfig.json`);
  `bun run typecheck` runs every `typecheck:*`. The api tsconfig has no
  `include`, so `apps/api/tests` is typechecked with `src`.
- Tests: `bun test apps/api/tests`, `bun test packages/<name>`, or `bun test`.
- Formatting: root Prettier (`.prettierrc`). Only `apps/www` uses Biome.

## Asserting on a drizzle `where` against a mock database

Checking only that `update`/`delete` was called lets a dropped leg of an
`or(...)` pass silently. Capture the condition passed to `.where()` and compile it
with `new PgDialect().sqlToQuery(condition)`, then assert on the SQL string, as
`packages/running/tests/deleteActivityByStravaId.test.ts` does.
