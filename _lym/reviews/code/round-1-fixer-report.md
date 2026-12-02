---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1 (`198ddd8f8`): `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut` now runs a failing `updateRelaunchRecord` while the directory is read-only and the held list is non-empty.
  Red-check: with the clear in `updateRelaunchRecord` moved to run on every return, the test failed through `lym gate test` (`usagelimitwait_test.go:669: recorded waits = []; want the one ended wait`).
  The clear was restored and `git diff` showed only the test change.
- F2 (`41829f529`, `51ffa5ab8`): `Run.Stop` folds the held waits into the reloaded record and empties the held list after a successful stop.
  The terminal branch of `updateRelaunchRecord` folds them into the handle's copy and keeps the held list.
  The doc comments of both now say so.
- F3 (`30af91550`, `51ffa5ab8`): the `unrecordedUsageWaits` field doc names relaunch-record writes, and a stop after the self-check showed `Stop` also empties it.
- F4: `_lym/landing/summary.md` design decision reworded for the stop's reload, and a Changes bullet added for `Stop`.
  `lym loom validate-description` reports ok.
  The file sits under `_lym`, which no commit of this worktree holds.

The `lym gate test ./internal/shuttleengine` run passed (tier0, every test) before the self-check doc edits; `go vet ./internal/shuttleengine` is clean after them.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `Stop` empties the held list but the field doc named only relaunch-record writes: fixed, the doc now names a stop.
- fix-consistency, LOW: `Stop` and `updateRelaunchRecord` differ on the terminal-left record: fixed differently, kept as is because the handle's copy already holds the wait on that path; the doc comments now state it.
- fix-consistency, LOW: `Stop` and `updateRelaunchRecord` docs omit the fold: fixed.
- fix-consistency, LOW: the description's Changes omit the `Stop` change: fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Gate repair

The gate refused the round for a comment line in `internal/shuttleengine/stop.go` that broke after a comma inside one sentence.
The `Stop` doc comment now holds one sentence per line.

## Disputed

None.

## Deferred

None.

## Rulings

None.
