---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The detached capture is driven at a running Drift-Baseline in capture_integration_test.go, which does start the child. The separate in-package gitFacts assertion is dropped: the same run reads gitFacts twice and fails when it ignores the merge record."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The producer change is as proposed. The wired setter also had to change: Store.SetAheadOf refuses an absent entry (internal/boardengine/store.go:838-840), so the proposed unconditional clear would fail a run with no board entry, which the dependency readers accept. aheadOfSetter now treats a clear for such a run as nothing to do."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "An undecodable record is replaced as a lost one is, not only an absent one, since SetAlignedTip would fail on it on every resume too. The closure logs nothing, because internal/logger is outside the shedrecipe import allowlist."
  - id: F8
    disposition: fixed-differently
    reason: "The check does not use clean(), whose reason ends 'commit or remove them on the task branch'. A commit there gives the head work of its own, which MergeParent refuses, so the reason says to remove the files and keep them elsewhere. The fix key's claim that newVerifyGate copies a dirty-path reader from deps is false: it wires verifytree.DirtyPaths itself (internal/landingshed/verifygate.go:165)."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

## What changed

- F1: `TestCapture_AfterTheParentMerge` in `internal/driftcli`; two test helpers shared with the existing capture test.
- F2: new `internal/shedrecipe/entries_dependencyawait_test.go` with `TestDependencyAwaitEntry`.
- F3: Run-Shed reads the progress record before the spawn; new during-the-spawn row.
- F4: `Dependency-Await` clears the mark with no record; `aheadOfSetter` skips a clear for a run with no board entry.
- F5: the Ahead-Check guard test drives `settledGuard()`.
- F6: `BranchPoint` logs an unreadable record and answers the merge base; new table row.
- F7: the `AlignTip` closure writes the record anew; `TestDependencyAwaitEntry_WritesTheMergeRecordAnew`.
- F8: `MergeParent` refuses a dirty task worktree; new refusal row.
- F9, F14: `planAheadModTime` is shared by the `ChildProgress` wiring and the dobby notice; new row and new wiring test.
- F10: respawn comments and the debug log line name both files, `dobbyengine` included.
- F11: new post-merge guard subtest.
- F12: mixed-commits row; the owed row asserts the failed push record's way forward.
- F13: merge record field assertions and `TestMergeParent_KeepsTheEarlierAlignedTip`.
- `_lym/landing/summary.md` is updated for these changes, and `lym loom validate-description` passes.

After the report was first written, a comment-layout check found added comment lines wrapped inside a sentence or 120 characters long.
Those comments are rewritten as one sentence per line, with no code change, in a commit of their own.

The final gate run of tier0 and tier1 over the changed packages, made after that rewrite, has no failure.

### Red checks

Each was run with the covered code broken, then the code was restored.

- `TestCapture_AfterTheParentMerge`: capture refused, HEAD is not the branch point.
- `TestDependencyAwaitEntry`, both rows: the expected text was missing from the error.
- `TestDependencyAwaitEntry_WritesTheMergeRecordAnew`, both rows: `Call()` failed to set the aligned tip.
- `TestInnerRun_RespawnCapStopsWithoutProgress`, during-the-spawn row: 3 spawns, want 6.
- `TestReadNoticeChild`, progress-write row: `RespawnCap` 3, want 0.
- `TestWire_ChildProgressReadsTheTaskWorktreesPlanAheadRecord`: zero time, want the record's.
- `TestDependencyAwait_Call_IsDoneAtOnce`, no record after the plan: no `SetAheadOf` call.
- `TestAheadCheckDeps_OverRealHub`, no-entry clear: "task not found".
- `TestBranchPoint`, undecodable row: decode error.
- `TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit`: admitted with an own commit.
- `TestAheadAwait_OverRealHub`: the guard subtest refused after the merge; the record-field assertion failed on an empty task head, and in a second run on an empty task base.
- `TestMergeParent_KeepsTheEarlierAlignedTip`: aligned tip empty.
- `TestAheadAwait_RefusesAMergeOfTheTasksOwnWork`: the mixed and owed rows missed their reason text; the dirty row got Done.

## Self-check

All four lenses returned a report.

- fix-code-correctness, LOW, the setter skipped a clear that origin's board could still need: fixed; it now skips only a run with no board entry.
- fix-consistency, LOW, the merge record docs said only a merge writes a record: fixed.
- fix-affected-set, LOW, the `progressTime` doc did not cover the zero-time call: fixed.
- fix-affected-set, LOW, the `RespawnCapReached` doc still said "after the last respawn": fixed.
- fix-affected-set, LOW, `TaskBase` was asserted by no test: fixed.
- fix-proposal, LOW, the `BranchPoint` doc overstated what the fallback gives: fixed in the doc. The behaviour stands, as it matches a lost record.

## Disputed

## Deferred

## Rulings
