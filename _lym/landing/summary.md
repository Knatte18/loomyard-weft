# Engine broad tests: shared rig, lock interleavings, first flows

`internal/fabricengine` gains a shared tier1 rig over `internal/hubforge` and a first set of broad tests that drive only the exported API.
The narrow tests these supersede are deleted in the same change, so the engine's builder-call cap falls from 2005 to 1975.

## What changes

- **Lock-wait hook.**
  `gitrepo.SetRemoteRefsWaitHook` installs a hook that `HoldRemoteRefs` calls with the lock file's path just before it waits on the remote-refs lock.
  In `internal/fabricengine`, `acquireHookedLock` now shares a `signalLockWait` helper with `acquirePushLock`, so the pair push lock signals `AwaitLockWaitForTest` too.
  `AwaitLockWaitForTest` installs both hooks, and `internal/gitrepo.SetRemoteRefsWaitHook` is added to the test-only-code allow list in `cmd/lym`.
  Production behaviour is unchanged: both hooks are nil outside tests.
- **Rig.**
  `broadrig_test.go` holds the shared rig and the assertion helpers for refs, worktrees, tags, junctions, files and `internal/fabriclayout` mutation kinds.
- **Lock interleaving tests** (`broadlocks_test.go`), one per lock with an exported holder.
  Each test holds the lock, starts the verb, waits until the hook shows the verb parked on the lock, writes the competing state, then releases.
  The order is fixed without timing.
  - `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited`
  - `TestPairPushLock_PushSendsTheCommitsMadeWhileItWaited`
  - `TestRemoteRefsLock_PullFetchesTheCommitPushedWhileItWaited`
- **Flow tests** (`broadflows_test.go`):
  - `TestAdd_WiresAPairAndRollsBackAFailedOne`
  - `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`
  - `TestCheckoutAndDetach_SwitchAndRestoreTheCodeSide`
  - `TestPruneAndCleanup_RemoveAStalePairThenArchiveItsOrphanBranch`
- **Deleted narrow tests** across the add, checkout, detach, hook, merge-lock, prune and remove test files, together with the `AddSnapshotForTest` and `PruneSnapshotForTest` helpers that only they used.
  `builderCallCap` is set to the measured total.

## Design decisions

- The tests assert only engine-exported errors and `internal/fabriclayout` mutation kinds, so the same tests can be run unchanged against a later restructuring of the engine.
- A lock with no exported holder (hub workspace, origin, move, replay) gets no interleaving test, only the flow tests of the verbs that take it.
- The remote-refs hook lives in `internal/gitrepo` and is set through a setter, so `gitrepo` does not import `fabricengine`.

## To check by hand

- **No unsupplied-seam test.**
  The diff holds no test pinning that a verb whose run would use an unsupplied required seam refuses before acting and names the seam.
  `internal/fabricengine/broadflows_test.go` and `internal/fabricengine/broadlocks_test.go` hold no such test, so confirm whether one already exists elsewhere or is still owed.
- **Test runs.**
  The new tests and the cap test `TestEngineTests_StayWithinTheBuilderCallCap` were not run by hand for this description.
- **Verbs that ask a field before and under the lock.**
  `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` covers `MergeIn`, which reads both sides' starts before the lock and again under it.
  It commits to both sides during the wait and asserts the recorded starts.
  `TestRemoteRefsLock_PullFetchesTheCommitPushedWhileItWaited` covers the upstream read the same way.

## Merge danger

`HoldRemoteRefs` runs on every fetch and push, so the one production change that matters is its hook call in `internal/gitrepo`.
The `internal/fabricengine` production changes only signal a wait.

**Door:** two-way
**Blast radius:** gitrepo
