---
id: 694e4f80-a57b-4e86-8b1c-83af71111b2b
subject: "Pending-jobs gate: cost constraints, rejected alternatives, guard gaps"
basis: ["pr#21", "pr#22", "doc:docs/job-polling.md", "test:apps/api/tests/pending-jobs-gate.test.ts", "test:apps/api/tests/job-insert-sites.test.ts"]
verified_at: 2026-12-01
anchors: ["apps/api/src/jobs/pending-jobs-gate.ts", "apps/api/src/jobs/enqueue-job.ts", "apps/api/src/routes/jobs.ts", "packages/jobs/src/command/retryJob.ts", "apps/api/tests/job-insert-sites.test.ts", "apps/api/tests/pending-jobs-gate.test.ts", "docs/job-polling.md"]
---

# Pending-jobs gate: cost constraints, rejected alternatives, guard gaps

`docs/job-polling.md` owns how the gate works (flag rules, `enqueueJob`, the
120-minute safety net, the multi-machine caveat). This page holds what it does not.

## Rejected: polling less often

Raising the tasks runner's `POLL_INTERVAL_MS` (5 s) was rejected. Every poll that
reaches Neon keeps compute awake for at least 5 billed minutes (the Launch plan
cannot shorten that), so a slower poll still bills around the clock and only adds
job latency. Keep the 5 s poll; keep Neon out of the idle path in the API.

## Do not shorten the recheck

`PENDING_JOBS_RECHECK_MS` trades latency for cost: each recheck bills ~75
CU-seconds. Fix latency by routing job creation through `enqueueJob`, never by
tightening the interval. The default is pinned by a test that builds the gate
without `recheckIntervalMs` and asserts the literal `120 * 60 * 1000`; changing
the constant means changing that test and `docs/job-polling.md` together.

## Guard gap

`apps/api/tests/job-insert-sites.test.ts` only forbids `.insert(Schema.jobs)`
outside `enqueue-job.ts` and string-checks that `routes/jobs.ts` contains both
`retryJob(` and `markMaybePending(`. Any other write that sets `status: 'pending'`
(as `packages/jobs/src/command/retryJob.ts` does via `update`) is unguarded: a new
caller of it that forgets to mark the gate leaves the job invisible for up to
120 minutes.

## Checking the effect

Neon project `shy-unit-63509903`: hourly `compute_unit_seconds` near 900 means
compute never suspended. With the gate, idle hours should sit well below that
(one recheck ≈ 75).
