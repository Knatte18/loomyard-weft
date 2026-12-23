# landingshed: test Finalize over real pairs, and cut its narrow tests

`TestFinalize_OverRealHub` now runs a real shell command as the landing gate, on real pairs of one hub.
The narrow tests it replaces are gone, and so are the Finalize, pre-merge and commit-status tests that guarded no costly mistake.
No production code changes.

The flow gained these checks:

- A failing gate lands nothing, and so does a passing gate that leaves a stray file in the tree.
- A parent ahead of its upstream, or diverged from it, is never merged into.
- A parent that takes a commit after the merge made without the lock is merged again under it.
  A later commit that conflicts with the task is resolved and gated again.
  The tree that lands is the tree the last gate passed.
- The ignored leftovers of a directory the parent deleted are removed, on a landing and on a resume after a stop.
  A file no rule ignores and a nested repository stay.
- The landing record names the landing commit and tells an empty landing from one with work.
- With pushes off, the task is marked done and no landing is recorded as owing a push.
- A failed write of the local PATTERN changes leaves the landing done and is reported in the notice.

## Design decisions

- A narrow test or row stays only when it alone guards one of five mistakes:
  lost work, a landing without gate or review, a push to the wrong place, the removal of a pair in use, or a wrong record.
- A refusal is tested once for each verb that must make it.
- A changed message, log line or order of calls can now land without a failing test.
- The fixtures the landing tests share stand in `landing_fixture_test.go`.
  Fields that only deleted tests set are gone from them.
- The change adds no top-level test and no new stand-in.

## Tests kept, with what each guards

| Test | What stays | Guards |
|---|---|---|
| `TestFinalize_StuckReasons` | Merge error, dirty guard, failed resolution, stopped run with and without its work on the parent | Lost work, wrong push |
| `TestFinalize_LockFirstAndFastForward` | A parent mid-merge, and one no longer a fast-forward | Lost work, wrong push |
| `TestFinalize_OwnerChecks` | One row for each owner refusal, failed read and hand-over | Wrong push |
| `TestFinalize_LandCheck` | A member with a pair, a forked pair, a failed read, a parent holding the work | Pair in use |
| `TestFinalize_HeadReadFailureFailsAWiredLanding` | Unchanged | Wrong record |
| `TestFinalize_LockRecheckAndLanding` | A lock released before the landing and during the retry, and an unreadable lock record | Landing without a gate |
| `TestFinalize_AutorunFiles`, `TestFinalize_LymDirsOutsideTheAnchor` | Every row that halts, and one that lands | Landing without review |
| `TestFinalize_LandingRecordAndIndexRow` | Held and lost landing commits, the kept tip, the pull request of a beam, a hand-over | Lost work, wrong record |
| `TestPreMerge_ClearsOwnParkedMergeIn` | The run's own parked merge, and each merge it must leave alone | Lost work |
| `TestParentMergeTip` | Ahead by owed landings, diverged, no upstream, pushes off | Wrong push |
| `TestFinalize_LockFreePassMergesTheUpstreamTipOfAnAheadParent`, `TestFinalize_LockFreePassStops` | A parent that changes before the lock, an ended run, a failed second read, a landing through GitHub | Wrong push |

## Tests removed

| Test | Covered by, or why none is needed |
|---|---|
| `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory` | `TestFinalize_OverRealHub`; its variants of the merge shape and of nested ignore rules have no replacement here |
| `TestFinalize_MergeMarkPushOrderAndVerdict` | `TestFinalize_OverRealHub` for the pushes-off landing; the order of calls guards nothing |
| `TestFinalize_MergeOptionsCarriesComposedMessage` | `TestFinalize_OverRealHub` reads the landing commit's message and its parents |
| `TestFinalize_MergeInRequiredRetry` | `TestFinalize_OverRealHub` makes the retry over a real conflict |
| `TestFinalize_RecordsTheLandingCommitOnTheFirstTry`, `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty` | `TestFinalize_OverRealHub` reads the written record |
| `TestFinalize_AppliesLocalPatternBeforeTheHandOff` | `TestFinalize_OverRealHub` for the failed write; the order guards nothing |
| `TestFinalize_ReconcileProceedsOrErrors` | A row of `TestFinalize_OwnerChecks` |
| `TestSetAlignedTip` | The ahead-await tests of `internal/loomcli` and `internal/shedrecipe` |
| `TestFinalize_RecordLandingFailureKeepsDone` | None: the failure is only logged |
| `TestNewFinalize_Refusals`, `TestFinalize_CancellationAtEntry_SurfacesAsError`, `TestFinalize_UnusableMessageInput_ErrorBeforeMergeOrCommit` | None: each ends in an error before anything moves |
| `TestFinalize_CommitStatus` | None: a failed commit ends in an error before the merge |
| `TestBranchPoint`, `TestHeadAheadWording`, `TestMergeRecord_RoundTripAndUndecodable` | None: a small choice, a wording and a codec that `TestFinalize_MergeJudgement` reads and writes |

Two rows also went from tests whose other rows stay as they were:
the dirty tree after the gate in `TestFinalizeVerify_DirtyTreeHalts`,
and the second failing gate in `TestFinalizeVerify_RetryMergeInIsBracketedAgain`.
`TestFinalize_MergesWithNoLockAndGatesUnderTheLock` and `TestFinalize_MergeJudgement` lost one row each.

## Figures for `internal/landingshed`

| | Before | After |
|---|---|---|
| Production lines | 13695 | 13695 |
| Test lines | 16744 | 15126 |
| Top-level tests | 136 | 119 |
| Git calls made by the tests | 1073 | 780 |

## To check by hand

- The comment on `Finalize.Call` says that a parent commit arriving between the gate and the parent-side merge
  is merged, gated and landed.
  That holds only for a commit that conflicts with the task.
  One that does not conflict is landed on without another gate run, so only the parent lock keeps such a commit out.
  A run of the new flow showed this, and the change leaves the code and the comment as they are.
- `docs/benchmarks/test-redundancy.md` is a generated report and still names some of the removed tests.
  Running `go run ./cmd/testtiming -redundancy` renews it.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
