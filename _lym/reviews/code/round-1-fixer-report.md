---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Items (a)-(j) are restored and the builder cap raised. TestHealthy_NarrowPathspecIsHealthy as restored still passed with the structural-directory union removed, so it gained an assertion that Healthy reports false once _lym is unwired. The self-check found four further members of the same set, restored too."
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Both proposed restores are made. The same subtest group had also lost the adopted weft's committed-marker check in AddAdoptsAMarkerlessBranchAtItsContentsAnchor, which is restored as well."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer report

F3 is the parent's decision and is left out.

## What changed

- **F1, F7:** restored the rows, assertions and tests of items (a)-(j).
  F7 needs no header change, since the junction health test is back.
- **F2:** `PrimeCodeRefusalStands` collects only refused code records again, and its behaviour bullet is gone from the change description.
- **F4:** restored the join flow's `ErrWarpBindingMismatch` assertion and the three committed-marker checks.
- **F5:** restored the `file_written` target assertion.
  A real way to fail `FileAtRevision` exists: corrupting the loose blob inside the write callback.
  A new subtest uses it to pin that a failed path read leaves no `file_written` entry.
- **F6:** reworded the doc of `TestPull_ReflogJudgesUnpushedAndRewinds`.
- **F8:** call sites now use `fabriccore` directly; the delegates, the alias block and the design-decision bullet are gone.
- **F9:** deleted `recordslive.go` and its test, and removed its lines from the package doc and the change description.
- **F10:** dropped the line figures from the change description.
  Its test counts are now 472 to 465, and its builder cap 2001.
  `lym loom validate-description` passes.

- **Gate repair:** the header comment of `cleanreason_integration_test.go` wrapped mid-sentence; it now breaks at the sentence boundary.

The `builderCallCap` raise has its `Loosened-Check:` trailer in a separate empty commit.

**Commit defect:** the F4 commit (`6975a3b4f`) also holds F9's deletion of `recordslive.go` and `recordslive_test.go`, which `git rm` had already staged.
That one commit does not compile; the F9 commit (`86bcf2fda`) and everything after it holds the intended state.
History is not rewritten.

## Verification

`lym gate test` passes: tier 0 on `internal/fabricengine` and `internal/fabriccore`, and tier 1 on `internal/fabricengine`.
`internal/fabriccore` was last run before the self-check fixes, which do not touch it.

## Red checks

Each test below failed with its code broken, and the breaks are restored.

| Test | Break | Failure |
|---|---|---|
| `TestResetPairCode_RemoteHalf`, SkipGit row | SkipGit skips the remote update | record holds only `worktree_reset` |
| `TestResetPairCode_RemoteHalf`, no-remote row | a missing origin errors | reset refused |
| `TestRecordsBranchLive` | `probesOrigins` ignores SkipPush | live = true |
| `TestHealthy_NarrowPathspecIsHealthy` | structural directories left out of the wired names | healthy with `_lym` unwired |
| `TestOpenParent_PrunableParentDirRemoved` | branch left out of the message | missing substring |
| `TestReconcileOrigin_Snapshot` | `Rewritten` always false | state `diverged` |
| `TestIsPushOwed` | no failure classes reads as owed | the four restored rows return true |
| `TestMoveCodeTo` | not-descending returns nil | no error |
| `TestBeamLineCommits` | way forward removed | error lacks `lym beam create` |
| `TestStatus_ReportsOptionalJunctionUnhealthy` | junction check always healthy | `JunctionHealthy` true |
| `TestPushPrimeCodeTip` | refusal never stands | want true |
| `TestCloneOneURL_JoinsTheNamespacedHub` | join flow loses the sentinel | `errors.Is` fails |
| `TestReconcile_RecordsMarkersOfMarkerlessWefts` | wrong anchor committed, on reconcile and on add | all three marker checks fail |
| `TestBolt_PullThenCommitWritten`, targets | every written path recorded | `old.md` among the targets |
| `TestBolt_PullThenCommitWritten`, corrupt blob | a path recorded before judging | one `file_written` entry |
| `TestBolt_PullThenCommitWritten`, never-held path | `ErrPathNotAtRevision` arm disabled | the write errors on `gone.md` |
| `TestRestoreDetached`, stale marker | marker not dropped | marker still stands |
| `TestClean_UntrackedFileMakesThePairNotClean` | records-side dirt dropped | reason names the code side only |
| `TestOriginCodeTipReadsAgainOnceARefMoves` | kept reading always answers | both rows read the old tip |

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, Healthy test docs promise only the healthy reading: fixed.
- fix-consistency, LOW, F4 commit holds F9's deletion: deferred.
- fix-affected-set, LOW, never-held path with a HEAD has no engine test: fixed.
- fix-affected-set, LOW, stale detach marker removal has no engine test: fixed.
- fix-affected-set, LOW, `Clean` reading records-side dirt has no engine test: fixed.
- fix-affected-set, LOW, code tip re-read after a ref moves has no engine test: fixed.

## Disputed

None.

## Deferred

- Self-check finding on `6975a3b4f`: the only remedy rewrites history, and the branch's commits are already on origin.

## Rulings

None.
