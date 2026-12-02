```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

## Goal points
The answer key is the decision record alone. It has no `Added after Discussion` entries. Its goal points come from the "Delivers:" line under `## Goal`, plus the builder-cap constraint that line takes.

- **G1:** extend the lock-wait test hook to `gitrepo`'s remote-refs lock and to any pair push path the hook misses.
- **G2:** a shared tier1 rig over `hubforge`, with assertion helpers for refs, worktrees, tags, junctions, files and mutation kinds.
- **G3:** one interleaving test per lock with an exported holder, at least one over a verb that reads a field before its lock and again under it.
- **G4:** the unsupplied-seam test.
- **G5:** broad flow tests:
  - add, with its rollback and with `core.hooksPath` set through `GIT_CONFIG_GLOBAL` in a test that does not call `t.Parallel`;
  - remove, with the archive tag and the remote teardown child;
  - checkout and detach;
  - cleanup and prune.
- **G6:** delete the narrow tests these supersede.
- **G7:** set `builderCallCap` to the measured total after the cut.

## Per change
- **C1** `internal/gitrepo/remoterefslock.go`: `remoteRefsWaitHook`, `SetRemoteRefsWaitHook`, and the hook call in `HoldRemoteRefs` → G1.
- **C2** `pushanchored.go:129`: `acquirePushLock` now calls `signalLockWait`. `merge.go` moves the hook call into `signalLockWait` and updates the comment → G1, the pair push path the hook missed.
- **C3** `export_test.go`: `AwaitLockWaitForTest` installs the gitrepo hook too, with its doc comment updated → G1.
- **C4** `cmd/lym/testonlycode_linux_test.go`: the allowlist entry for `SetRemoteRefsWaitHook` → forced by C1, since only tests call the new production setter.
- **C5** `broadrig_test.go` → G2.
  - Tag reads go through `refAt`, which peels tags, and through the existing `archiveTagsAt`.
- **C6** `broadlocks_test.go` → G3.
  - It holds the three tests `HoldRecordsWriteLock`, `HoldPairPushLock` and `HoldRemoteRefs`.
  - `MergeIn` is the verb that reads its starts before the lock and again under it.
- **C7** `broadflows_test.go` → G5.
  - The add test calls no `t.Parallel` and sets `GIT_CONFIG_GLOBAL`.
  - The `WithRemote` subtest of remove asserts `RemoteBranchDeleted`, which `remove.go:200` reads from the teardown result.
  - Checkout and detach, and prune then cleanup, are both covered.
- **C8** deleted tests and rows → G6:
  - `add_rollback_adopt_test.go`: two tests;
  - `checkout_rollback_test.go`;
  - `detach_integration_test.go` rows;
  - `hook_test.go` hooksPath test;
  - `mergelock_integration_test.go` starts test;
  - `prune_dirty_integration_test.go`;
  - `remove_archive_integration_test.go`: two tests.
- **C9** `export_test.go`: `AddSnapshotForTest` and `PruneSnapshotForTest` removed → forced by C8, which removed their last callers.
- **C10** `builderbudget_test.go:24`: cap 2005 → 1975 → G7.
- **C11** commits d266fd2b9 and 587d0943c: comment rewrites only → forced by C5–C7.

## Per goal point
- **G1:** C1, C2, C3, plus the forced C4.
- **G2:** C5.
- **G3:** C6.
- **G4:** no change builds it. The existing `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` already satisfies it:
  - it is tier1, in `codetipsettle_integration_test.go:85`;
  - it asserts that each verb's refusal names the seam;
  - it asserts that the refs, heads and mutations stay unchanged, and that Add creates no lock file.
  - D7's list is of tests the engine keeps, so keeping this one meets the point, and `_lym/landing/summary.md` says so. No finding.
- **G5:** C7.
- **G6:** C8, with C9 forced by it.
- **G7:** C10.

## Findings
None. Every change traces to a goal point or is forced by one that does, and every goal point is built or already met.

The records write lock still has other "WhileWaitingForLock" tests in `mergelock_integration_test.go` (lines 107–296). Each pins a distinct refusal that the new test does not cover, so G6 does not require deleting them. Cutting the rest of the engine tests is for later parts of D7.

No throwaway repositories created.

Tool calls:
1. Grepped `remove.go` for how the teardown child's result reaches `RemoveResult`, and listed the remaining lock and teardown test functions. My context did not show whether `WithRemote` exercises the teardown child, or which narrow lock tests remain.
