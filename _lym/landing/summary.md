# Fold cleanupcli's subpath scratch test into its main cleanup flow

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/cleanupcli` among the costliest Go test packages by the processes and git calls its tests start.
This change cuts that cost by folding one test into another. Only a test file changes.

The package already started few fixtures: one broad flow drove `lym cleanup` through every step over a single hub.
Its one other hub-backed test copied a hub anchored at the `backend` subpath, only to check that the scratch segment sweeps `.scratch` at the prime's anchor.
Because that hub had a different shape, the test binary built a second hub template for it.
The main flow now runs over the `backend`-anchored hub instead, and its existing scratch steps check the same thing.
The subpath test is deleted.

| `internal/cleanupcli` | Before | After |
|---|---|---|
| Processes | 640 | 549 |
| Git calls | 638 | 547 |
| Top-level tests | 6 | 5 |

Before is the package's recorded cost baseline.
After is one run of the package's tests at the branch tip, on the same machines and with the same test settings.

## Design decisions

- Each `lym cleanup` call in the flow now starts from its worktree's anchor directory, since the verb refuses any other directory in the worktree.
  That holds for the prime and for the pair and beam calls.
- No other fold was worth making.
  The remaining tests are in-memory or temp-directory table tests that start no git and build no hub.
  The temp-sweep test starts `unshare` and has to stay apart, because it sets `TMPDIR`.
- The package's cost baseline is not edited here.

## To check by hand

- `TestSweepUserTempRemovesATreeTheUserCannot` was skipped in the measured run, because its machine maps the user no subordinate id. This change does not touch it.

## Merge danger

**Door:** two-way
**Blast radius:** cleanupcli
