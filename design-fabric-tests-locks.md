# Engine broad tests, part 1: the shared rig, the lock interleaving tests, the unsupplied-seam test and the add, remove, checkout, detach, cleanup and prune flows

`fabric-tests-locks` · Task · enhancement, fabric, git · draft

Decision record: [Sketch](decision-fabric-tests-locks.md)

Depends on: [`keep-landed-run-records`](design-keep-landed-run-records.md), [`tests-broad-not-every-corner`](design-tests-broad-not-every-corner.md)

Filed from the Sketch `fabric-engine-redesign`.

Takes: D7's list and its constraint that a card adding broad tests removes narrow tests in the same card, so `builderCallCap` (2,001) holds; the record's D7 rule, not PATTERN-fabric-core's current Tests section, decides which engine tests go, since the PATTERN rewrite lands in fabric-engine-comment-cut. `AwaitLockWaitForTest` (`internal/fabricengine/export_test.go`) already fires through `acquireHookedLock` for the weft write lock, the pull wait lock and the pair push lock at `pushclassified.go`, so the extension D7 names adds the remote-refs lock in `internal/gitrepo/remoterefslock.go` and any pair push path the hook misses.
Delivers: D7's steps: the lock-wait test hook extended to `gitrepo`'s remote-refs lock, the only engine production change before D1's before side; a shared tier1 rig over `internal/hubforge` with assertion helpers for refs, worktrees, tags, junctions, files and `internal/fabriclayout` mutation kinds; one interleaving test per lock with an exported holder (`HoldRecordsWriteLock`, `HoldPairPushLock`, `HoldRemoteRefs`), at least one over a verb whose rule asks a field before and under its lock; the unsupplied-seam test; the broad flow tests of add (rollback, and `core.hooksPath` through `GIT_CONFIG_GLOBAL` without `t.Parallel`), remove (archive tag, remote teardown child), checkout and detach, cleanup and prune; and the deletion of the narrow tests these supersede
Exports: the broad-test rig and assertion helpers in `internal/fabricengine`'s test files, and the remote-refs lock's lock-wait hook in `internal/gitrepo`

The part changes these packages:

- internal/fabricengine (about 1420 changed lines)
- internal/gitrepo (about 80 changed lines)
