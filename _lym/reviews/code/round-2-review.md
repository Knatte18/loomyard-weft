---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: _lym/landing/summary.md:67
    summary: "The board entry's tier1 target of 5 s is still unmet, and the change description's after figures no longer describe the final code: they were taken at a3876199d with 18 Ensure calls in the tier1 files, while HEAD holds 23 after the round-1 fixes restored walks, so the 'tier1 walks halved' claim in the summary title, docs/research/README.md and the report's outcome preamble is false at HEAD (36 to 23)."
    fix: "Bar: tier1 package time of ./internal/hubreconcile at or under 5 s, from 11.73 s and 6.54 s at a3876199d (a farm tier1 run at HEAD this round took 7.4 s wall). Candidate, unverified to reach the bar: take TestEnsure_WithoutANotifierOrAWorkingSeam's shared hub template build off the parallel tests' critical path (it runs serially because it swaps the process's notifier and worktree seam), and cut TestEnsure_StaleWalk further, the longest parallel flow. Whatever the outcome, re-measure at the final commit with `lym gate test --wait --no-carry --host local --tier <n> ./internal/hubreconcile -- -count=1 -v`, two runs per tier, and replace the After rows and the Count table in summary.md's Measurements section with those figures and HEAD's counts. Then make every 'halved' claim match the measured count: the summary's title line, the outcome line of `internal/hubreconcile` in docs/research/README.md, and the outcome in docs/research/speed/test-time-remeasure-2026-12-06/report.md's preamble (for instance 'its tier1 walks cut from 36 to 23')."
prior:
  - id: F1
    status: resolved
    answer: The MidMerge row is back first in TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove. With the guard broken, the shell would write and commit into a prime with a fabric merge record, so the row fails on the prime commit count or on Ensure's error.
  - id: F2
    status: resolved
    answer: afterRunSettingsCarrySave and EnsureFailingRunSettingsCarry are restored. The failed-carry walk asserts the stamp absent, and the next Ensure would return early on a written stamp and fail the run_settings assertion too.
  - id: F3
    status: resolved
    answer: TestEnsure_UnpushedHubWideCommit is restored with both subtests, the rerun walk dropped in favour of TestEnsure_StaleWalk's boardSyncs count of two.
  - id: F4
    status: open
    answer: No code change addressed the 5 s bar, and the figures are still from a3876199d; carried as F1.
  - id: F5
    status: resolved
    answer: The cross-module second walk is folded back. Commit 94c532233 carries a Loosened-Check trailer with a measured cause for each of the two other dropped assertions.
  - id: F6
    status: resolved
    answer: moveBeamDefaultsToPrime appends the uncommitted attribute only when the prime is not mid-merge.
---

### [MEDIUM] The 5 s tier1 target is unmet, and the after figures predate the final code

**Location:** `_lym/landing/summary.md:67`

**Issue:** The amended board entry asks for tier1 at 5 s.
It also asks for two runs per tier on the final commit.
The Measurements section reports runs at `a3876199d` only.
The round-1 fixes then restored the mid-merge row, the failed-carry walk and `TestEnsure_UnpushedHubWideCommit`.
Counting `hubreconcile.Ensure*(` calls in the package's `_integration_test.go` files gives 36 at the base, 18 at `a3876199d` and 23 at HEAD.
The "tier1 walks halved" wording in the summary title and in both research docs held at `a3876199d` and is false at HEAD.
A tier1 gate run at HEAD on the farm passed 81 tests in 7.4 s wall, still above the bar.

## Focus answers

- `moveBeamDefaultsToPrime` with a prime mid-merge: the restored `MidMerge` row of `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` fails if the shell stops skipping.
  The prime's `beam.yaml` is unset there, so a move would write and try to commit it.
  The row then fails on the error, the prime file's bytes or the commit count.
  `TestPrimeTakesBeamMove` holds the pure decision.
- `carryMovedRunSettings`: `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` drives `EnsureFailingRunSettingsCarry` and asserts the stamp absent.
  The board beam setting leaves on that walk, since the prime has no upstream and already took the move.
  With nothing else held back, a dropped `carrySkipped` would stamp the build, failing both that assertion and the next walk's run_settings check.
- `TestEnsure_UnpushedHubWideCommit`'s two subtests cover the replay over an upstream moved on other paths and the stale stamp over a same-file change.
- Dropped base assertions:
  - The cross-module second walk is folded back.
  - The refusing seam's stamp and the current-overview commit carry `Loosened-Check:` trailers with measured package times.
  - The current-stamp skip is held by `TestEnsure_HeldLockTimesOutUnlessTheStampIsCurrent`'s `TheRunningBuildsStamp` row.
  - The cross-module restore is held by `TestSnapshotConfig_RestoresTheWalksOwnWritesAndKeepsAnotherProcesss`, including the created `arras.local.yaml`.
  - The skipped hub-wide write's missing carry is held by `TestEnsure_WithoutANotifierOrAWorkingSeam`'s run_settings check.
  - The refused beam value is held by `TestMoveBeamDefaultsToPrime_KeepsARefusedValueWithoutOpeningThePrime`.
  - The account number held through a pair call runs the same `reconcileWorktree` path as the remaining full walk's assertion.

## Rejected

- The `planBeamMove` refactor keeps the base's semantics: a refused setting never `Waits()`, so the refused-only early return reports the same lines as before.
- `classifyCommitFailure` and `walkOutcome` reproduce the base's branches exactly, and `walk.go`'s use of them reads the same.
- `TestPrimeTakesBeamMove` alongside the tier1 `MidMerge` row is not redundant: the row pins the shell's read of the merge state, and the table pins the decision.
