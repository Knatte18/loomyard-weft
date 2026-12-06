---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

F4 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- F1, F2 and F3 share files, so one commit holds them: `facb4502b`.
  - F1: `ensure_integration_test.go` has the `MidMerge` row back as the first row of `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove`, and its doc line opens with "a merge in progress".
  - F2: `walk.go` has the `afterRunSettingsCarrySave` hook field again, and `carryMovedRunSettings` takes `hooks walkHooks` and passes the hook to `RewriteEntrySettings`.
    `carry_test.go` passes `walkHooks{}` at both calls.
    `export_test.go` has `EnsureFailingRunSettingsCarry` and the `errors` import again.
    `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` has the failed-carry step and its doc line again.
  - F3: `TestEnsure_UnpushedHubWideCommit` is back with `unpushedHubWide`, `arrangeUnpushedHubWide`, `moveUpstream` and the `boardkit` import, without the rerun walk in its first subtest.
- F5: `94c532233` folds a second walk back into the end of `TestEnsure_MovesKeysAcrossModules`, which asserts no board or pair commit.
  Its message carries one `Loosened-Check:` trailer for each of the two assertions this round leaves dropped.
- F6: `8f3fa1cc0` logs `uncommitted` in `moveBeamDefaultsToPrime` only when `midMerge` is false.
- The change description at `_lym/landing/summary.md` now matches the restored walks, rows and test (the self-check's consistency findings).
  `lym loom validate-description` reports ok.
- Gate: `lym gate test ./internal/hubreconcile --tier 0 --tier 1` passed 81 of 81 before the commits.
  `lym loom lint-comments` was clean.

Red-checks, each run through `lym gate test ./internal/hubreconcile --tier 1` with a `-run` filter:
- `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove/MidMerge` failed with `primeTakesBeamMove(false, uncommitted)` in place:
  the walk went on to the move and returned "a merge is in progress" where no error was wanted.
- `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` failed with `_ = carryMovedRunSettings(...)` in place:
  the stamp was written after the failed carry, `run_settings` stayed unrolled and no notice was mailed.
- Both breaks were restored, and `git diff` and `git status` were empty afterwards.
- Not red-checked: `TestEnsure_UnpushedHubWideCommit`, since the replay it covers lives in the board engine outside this package and no break of it was made here.
- Not red-checked: the second walk added to `TestEnsure_MovesKeysAcrossModules`, since breaking the idempotence of a cross-module move needs a change to several module reinterpretations.

## Self-check

- fix-code-correctness, LOW, F6 log traced for a mid-merge and a clean prime: no wrong result, fixed as is, nothing to change.
- fix-code-correctness, MEDIUM, F3 and F5 tests not red-checked: fixed by naming both as not red-checked above.
- fix-code-correctness, LOW, `Loosened-Check` causes cite package times only: the Measurements table holds no per-assertion figure, and the review's fix named those times, so the trailers stay as written.
- fix-consistency, MEDIUM, five `summary.md` lines (16, 26, 27, 28, 31 and 40-41) contradicting the restored code and tests: fixed in the change description.
- fix-consistency, LOW, `summary.md:15` "names both facts": fixed in the change description.
- fix-consistency, LOW, `summary.md:60` test count: fixed, recounted as 30 with `grep -c "^func Test"`.
- fix-consistency, LOW, after-timings and trailer causes measured before the restores: fixed differently, by a note under Measurements that those figures predate the restores; no re-measurement is made here, since the parent's F4 ruling governs the timing work.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. F4 is held by the parent.

## Rulings

None reached this round.
