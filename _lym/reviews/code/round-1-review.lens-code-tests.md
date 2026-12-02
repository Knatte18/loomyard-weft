```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or changes, I looked for the test that would fail if it broke, and for narrow tests the diff adds that a broad test could hold.

**Critical behaviours and the tests that pin them**

1. **Reconcile sweep reads each pair afresh** (`FieldSweepPair` and the pair fields are cursors). Pinned by `TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin` (`internal/fabricengine/broadreconcile_test.go:81`), which walks three pairs.
2. **Cleanup sweep archives the orphan's tip, now read through `reader.branchTip`, before deleting it.** Pinned by `TestPruneAndCleanup_RemoveAStalePairThenArchiveItsOrphanBranch` (`internal/fabricengine/broadflows_test.go:373`).
3. **Remote teardown archive tag before the delete** (`FieldArchiveTags` and `FieldTeardownOrigin` cursors, `localRefs` through the reader). Pinned by the `Remove` remote test in `internal/fabricengine/broadflows_test.go:166-234`, which asserts origin's archive tag at the records tip.
4. **Takeover fetches under the teardown lock and moves onto the tip pushed during the wait.** Pinned by the new `TestTeardownLock_TakeOverMovesOntoTheTipPushedWhileItWaited` (`broadlocks_test.go:26`). It asserts what its name says.
5. **Takeover landing re-reads its branch and retry on each rejected push** (`FieldTakeoverBranch` and `FieldTakeoverRetry` cursors). None: the engine's takeover tests assert `Retries = 0` (`broadmerge_test.go`, subtest at line 431+84).
6. **Task-branch discard reads the local tip in process and asks ancestry in both directions** (`FieldDiscardAncestry` cursor) before deleting the branch locally and on origin. None: no test calls `DiscardTaskBranch` on real repositories. `internal/battencli/cancel_test.go:225` and `cleanup_test.go` stub it.
7. **`LocalConfig` reads `branch.*` and `remote.*` keys, which feed `RecordsBranchHasUpstream`.** Pinned by the new `TestLocalConfig` (`internal/gitrepo/remote_integration_test.go:113`) and by the existing callers' tests in `internal/fabricengine/broadsync_test.go`.
8. **Origin judge backoff re-reads `FieldOriginRefs` through `Reread`.** The read semantics are unchanged (`Reread` always reads), so this is no new risk.
9. **The reader reads a non-cursor field again under a later phase's lock** (D2, D7). No moved verb's rule asks one non-cursor field in two phases, so no engine test can reach it. The new takeover test asks different fields before and under the lock (`FieldSeams`, then `FieldTakeoverFetch`). This is not critical today; I record it as an observation, not a finding.
10. **`branchTip`/`localRefs` fall back to git when the ref storage is not files.** No engine test covers it; only `internal/dotgit/worktrees_test.go` touches ref storage. A break gives an error, not a wrong action, so it is not critical and raises no finding.

**Findings**

- **MEDIUM / design**
  - Location: `internal/fabricengine/taskbranchdiscard.go:116-140`
  - Summary: The diff moves the discard's local-tip read in process (`reader.branchTip`) and marks the ancestry a cursor. No test drives `DiscardTaskBranch` over real repositories, so a break would go unnoticed. Such a break could reuse the first direction's ancestry answer, or misread the local tip, and delete an unlanded task branch locally and on origin.
  - Evidence: `taskbranchdiscard.go:125,740` in the diff. A grep finds `DiscardTaskBranch(` in no `_test.go` file; battencli stubs it at `internal/battencli/cancel_test.go:225`.
- **MEDIUM / design**
  - Location: `internal/fabricengine/takeoverwrite.go:304-326`
  - Summary: The landing's branch and retry reads are now cursor fields, and the retry fetch goes through the reader's handle. No test drives a rejected takeover push, so a regression to a once-a-phase read would leave a retry deciding on a stale tip and could lose the takeover entry.
  - Evidence: The diff's `takeoverwrite.go` `reader()` with `cursorField` calls. `broadmerge_test.go` (`TestTakeOverRun_…`, line 431+84) asserts `Retries = 0`. No `_test.go` asserts a non-zero takeover retry.
- **LOW / consistency**
  - Location: `internal/fabricengine/broadlocks_test.go:26`
  - Summary: The new test builds its own takeover hub through `newBroadTakeoverHub`, adding builder calls. `TestTakeOverRun_MovesARunToThisMachineOrRefusesWithNothingMoved`, subtest `RefusesOnAHeldTeardownLockAndThenTakesTheRunOver`, already holds the same slug's teardown lock on such a hub and then takes the run over. That subtest could hold the wait-and-push case as a further step on the same hub.
  - Evidence: `broadmerge_test.go:431-520` (the subtest at relative lines 5-87) and `broadlocks_test.go:147-182` in the diff.

I created no throwaway repositories.

**Tool calls**

1. Grep of engine, gitrepo and dotgit tests for ref-storage, reconcile, takeover, discard, teardown and cleanup tests: the manifest named no test files covering the cursor fields.
2. Read of the reconcile broad test's pair setup, the takeover test's retry assertions and the remote teardown tests: needed to see whether they reach the cursor paths.
3. Grep for tests of takeover retries or rejections, discard, remote warp, archive tags and the upstream read: needed to find who pins each critical behaviour.
4. Grep of the battencli cleanup and cancel tests: needed to see whether they drive the discard for real or stub it.
5. Grep for any `DiscardTaskBranch(` call in tests: needed to confirm that no real-repository test of the discard exists.
