---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report — code review, round 1

## What changed

### F1

- Added `t.Parallel()` to each top-level tier0 test of `internal/loomcli` that lacked it and touches no process-wide state.
  Commits `aad2a157e` and `4e5afafc7`; the second adds `TestStepRunsNote_StopsTheStepsRunsAndNamesTheRest`, which the self-check found missed.
- The files the review left unverified (`start_driver_test.go`, `start_midmerge_test.go`, `cli_test.go`, `circling_test.go`, `validate_test.go`, `parity_test.go`):
  I read the bodies of their serial tier0 tests and found no `t.Setenv`, `t.Chdir`, `logcapture` or write to a package variable or cobra global.
- The tests that stay serial use the cobra global, `t.Setenv` (directly or through `markDoneFixtureDir`) or `logcapture`.
  Each already had a comment naming that state, at the test or atop its file, so no comment was added.
- `_lym/landing/summary.md`: the "What stays serial" bullet names all those classes, "What changes" covers the offline tests,
  the design bullet is limited to the tmux-tier tests,
  and a line under "Measurements" says the "After" run was made before the offline tests were marked parallel.

### F2

- `_lym/landing/summary.md`: "What changes" states twelve tmux-tier tests and the offline repository-scan guard, which the hunks of `547298fb5` bear out.
- The message of `547298fb5` is not reworded; the message of `aad2a157e` records the correct count.

`lym loom validate-description` passes after the last edit.

### Verification

- No test was added and no assertion changed, so there was nothing to red-check.
- `lym gate test ./internal/loomcli -- -count=3`: tier0 passed.
- `lym gate test --tier 2 ./internal/loomcli -- -count=1`: 2305 passed, 0 failed, 34.7 s wall.
  This run preceded `4e5afafc7`.
- `lym gate test ./internal/loomcli -- -count=1` after the `looparm_test.go` edit: tier0 passed, 0 failed.
- `lym gate test ./internal/loomcli -- -race -count=1`, before `4e5afafc7`: **failed**.
  It logged two data race reports, both in `TestStageReporter_NamesARunningStageOnItsTimersUntilTheRunEnds`:
  `validateprogress_test.go:113` reads a `bytes.Buffer` while `validateprogress.go:120` writes it.
  The run's log is `_bolt/.lym/gate/runs/20261201T063133Z-tier0-1651095.log` in the hub.
  This round did not touch that test or the reporter, and no finding covers it, so it is left as is for the parent to weigh.

## Self-check

- fix-consistency, LOW: the design bullet "Why these tests can run in parallel" read as covering the offline tests. Fixed as proposed.
- fix-code-correctness: no findings.
- fix-proposal, LOW: the same design bullet, merged with the fix-consistency finding. Fixed as proposed.
- fix-affected-set, MEDIUM: `TestStepRunsNote_StopsTheStepsRunsAndNamesTheRest` was still serial. Fixed as proposed.

## Disputed

None.

## Deferred

Nothing deferred.

## Rulings

None.
