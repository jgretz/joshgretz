---
id: a346638b-312b-4a4c-8560-f24ed680d42b
subject: "Deleting duplicate activities: start_date_local, manual edits, cross-file invariants"
basis: ["test:packages/running/tests/deleteActivityByStravaId.test.ts", "test:packages/running/tests/findDuplicateActivityCandidates.test.ts"]
verified_at: 2026-12-01
anchors: ["packages/running/src/command/deleteActivityByStravaId.ts", "packages/running/src/query/findDuplicateActivityCandidates.ts", "packages/running/src/services/manualActivityOverrides.ts", "packages/running/src/services/mapStravaActivityToRunningActivity.ts", "apps/www/src/components/admin/duplicate-pair.tsx", "apps/api/src/routes/running.ts"]
---

# Deleting duplicate activities: start_date_local, manual edits, cross-file invariants

The rules are explained in comments at each site; this page names the
couplings between files, which no single comment shows.

## `start_date_local` is the delete's success signal

`deleteActivityByStravaId` returns the deleted row's `start_date_local`, and
`DELETE /activities/by-strava-id/:strava_id` (`apps/api/src/routes/running.ts`)
answers 404 when that is null. A row with a NULL `start_date_local` is deleted
anyway, so the operator sees a failure after the row is gone. Any query offering
delete candidates (`findDuplicateActivityCandidates`) must require
`start_date_local IS NOT NULL` and must not fall back to `start_date`, which is
UTC and would be compared against a local clock.

## "Manual edit" means "a re-import cannot rebuild it"

Two copies of one rule must stay in sync: `manualOverridesFor` in
`packages/running/src/services/manualActivityOverrides.ts` (what the delete
carries to a survivor) and the warning in
`apps/www/src/components/admin/duplicate-pair.tsx` (www cannot import the
package). Both follow the Strava mapper:

- `featured_marathon` is never written by `mapStravaActivityToRunningActivity`,
  so it is always hand-set.
- `location_*` is reverse-geocoded from `start_latlng` on import, so it counts
  only when the row has no `start_lat`/`start_lng`.

Changing what the mapper writes changes both rules.

## Atomicity

The carry to the survivor, the `personal_records` unlink and the delete share one
transaction inside one `InjectIn` command, because separately injected commands
cannot share a transaction. Logs claiming a carry or loss run after the commit.
