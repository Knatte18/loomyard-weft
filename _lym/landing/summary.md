# Engine broad tests: shared rig, lock interleaving and pair verb flows

`internal/fabricengine` gets a small set of broad tests over real repositories in place of narrow ones.
Each drives only the exported API, with the lock-wait hook as its one test seam, and asserts through refs, worktrees, junctions, files, exported errors and `fabriclayout` mutation kinds.

## Production change

The lock-wait hook now reaches the two locks it missed.

- `internal/gitrepo/remoterefslock.go`: `HoldRemoteRefs` calls a new wait hook with the lock file's path before it waits.
  `SetRemoteRefsWaitHook` installs it; it is nil in production.
  Since only tests call the setter, it takes an entry in the test-only-code allowlist in `cmd/lym/testonlycode_linux_test.go`.
- `internal/fabricengine/pushanchored.go`: `acquirePushLock`, which every pair push and `HoldPairPushLock` go through, signals the wait as `acquireHookedLock` already did.
  `signalLockWait` in `merge.go` holds the one call to the hook.
- `AwaitLockWaitForTest` installs one dispatch for both hooks, so a test registers a remote-refs lock path just as it registers a fabric lock path.

## Tests

- `broadrig_test.go`: the shared rig.
  It provides a fresh hub and pair, and `parkOnHeldLock`, which starts a verb while the test holds a lock and returns once the hook shows the verb waiting.
  The rest are reads and assertions: `refAt`, `requireStands`, `requireJunction` and `requireMutations`.
- `broadlocks_test.go`: one interleaving test per lock with an exported holder.
  - `HoldRecordsWriteLock`: MergeIn, whose rule reads the starts before the lock and again under it, records the commits landed on both sides during the wait.
  - `HoldPairPushLock`: `PushPairAnchored` sends the code and records commits made during the wait.
  - `gitrepo`'s `HoldRemoteRefs`: Pull reads the records upstream before the lock and fetches under it.
    It brings the records side to the commit another clone pushed during the wait.
- `broadflows_test.go`: the flow tests.
  - Add: one fresh add checks worktrees, branches, the `_lym` junction and its mutations.
    It also checks that the post-checkout hook lands where `core.hooksPath` points in a `GIT_CONFIG_GLOBAL` config.
    That test calls no `t.Parallel`.
    In a second add, the pair's code branch on origin tracks a real `_lym` directory, so wiring fails.
    The rollback removes both worktrees and the adopted local branch, and leaves origin's branch and the archive tags unchanged.
  - Remove: with remote, both worktrees and branches go, the records tip gets its archive tag on origin, and the remote steps delete origin's records branch.
    With origin unreachable, the local teardown runs, a local archive tag keeps the tip, and the error wraps `ErrArchiveFailed`.
  - Checkout and detach on one hub: a checkout switches both sides and keeps the junction.
    A checkout that fails at wiring rolls back and deletes the records branch it adopted from origin.
    Detach is refused over an untracked file, then detaches.
    Restore returns to the branch, drops a stale marker, and fails, naming the marker, when the marker names no branch.
  - Prune then cleanup: prune protects dirty records work until forced and never removes an unowned directory.
    Cleanup then reports the orphan records branch, and under apply archives it on origin and deletes it there and locally.

## Design decisions

- The unsupplied-seam test already exists as `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` in `codetipsettle_integration_test.go`.
  It drives exported verbs with a required seam unset and asserts each refuses before acting, naming the seam.
  It stays as the engine's test of that flow shape.
- No test of these flows uses a seam beyond the lock-wait hook.
  Add's rollback comes from origin's branch content instead of the before-wiring hook,
  and checkout's rollback from a real `_lym` directory.
- `HoldPairPushLock` itself goes through `acquirePushLock`, so a test registers the lock path after taking the lock.

## Deleted tests

These tests are covered by the new ones:

- `TestAdd_WiresJunctionsEagerly` and `TestAddRollback_AdoptedWarpBranchLocalCopyDeleted`;
- `TestAddRollback_LeavesNoArchiveTag` and `TestRemove_UnreachableOriginFailsClosed`;
- `TestInstallPostCheckoutHook_HonoursCoreHooksPath`;
- `TestMergeIn_StartsAreReReadUnderLock`;
- `TestCheckout_FailureDeletesWeftBranchAdoptedFromOrigin`, with its file `checkout_rollback_test.go`;
- `TestPrune_ProtectsDirtyWeftWorktreeUntilForced`, with its file `prune_dirty_integration_test.go`;
- the detach rows the detach flow covers.
  `TestRestoreDetached` and `TestCheckoutDetached` keep one row each, as `TestRestoreDetached_RemovesIgnoredOutputInADeletedDirectory`
  and `TestCheckoutDetached_AMarkedPairOfASubpathAnchorReadsCleanAndByItsBranch`.

`AddSnapshotForTest` and `PruneSnapshotForTest` lost their last callers and are removed from `export_test.go`.
The engine's fixture builder calls fall from 2,005 to 1,975, and `builderCallCap` drops to 1,975.

## Merge danger

**Door:** two-way
**Blast radius:** fabricengine
