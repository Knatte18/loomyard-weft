```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, I looked for a test row that would fail if it broke.

**Per-behaviour list**

| # | Behaviour | Test row that pins it |
|---|---|---|
| 1 | `PullThenCommitWritten` fetches before it waits on the board push lock, with the board write lock free during the wait | `TestBolt_PullThenCommitWritten` / "a held push lock delays the drop and the write, with the fetch done and the board write lock free" (`internal/fabricengine/boltpullfirst_integration_test.go:611`). On the old code the tracking ref never moves while the lock is held, so the row fails at its deadline. **Pinned.** |
| 2 | `Bolt.Pull` takes the same path (`fetchForPull` → `pullLocked`) | No row of its own. It runs the same two helpers as `PullThenCommitWritten`, so row 1 covers the shared order and `TestBolt_PullHeldByAPauseWithoutTheBoardWriteLock` (`boltpullfirst_integration_test.go:112`) covers its gate. **Covered through the shared path.** |
| 3 | `pullFetched` handles a late `fetchErr`: a fetch failure skips as `fetch_failed`, and a board with no upstream does nothing | Rows "fetch failure skips with nothing written" (`:456`, asserting `BoltSkipFetchFailed` at `:466`) and "a board with no upstream writes and commits" (`:529`). **Pinned.** |
| 4 | `fetchForPull` errors when the store's origin layout cannot be read | `TestBolt_PullThenCommitWritten_RefusesARecordsStoreWithNoNamespacedFetchRefspec` (`:673`). **Pinned.** |
| 5 | `pullLocked` releases both locks on error and returns the held write lock on success and on a skip | Rows "conflicting … skips diverged" (`:399`) and "dirty file on a touched path skips dirty" (`:588`) take the skip return. A leaked lock there would only hang a later caller, and no row checks the locks after a skip or an error. **Partly pinned; no finding, since error-path release follows the same pattern as before.** |
| 6 | `lockWeftForReplay` order is now push lock, then weft write lock | **None.** `TestPull_ReplayHeldByAPauseWithoutTheWeftLocks` (`pull_integration_test.go:364`) only asserts both locks are free while the pause gate holds the call. That is true under either order, so it passes on the old code. |
| 7 | `retryBoltPush` fetches before the push lock, try-acquires the write lock after the push lock, and releases the write lock before `PushRebaseFree` | **None for the order or the release.** `TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks` (`boltpullfirst_integration_test.go:163`) checks only that both locks are free at pause waits, which both orders satisfy. The `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict` rows (`:701`–`:783`) pin replay outcomes, not lock scope. |
| 8 | `retryWeftPush` releases the weft write lock before `PushRebaseFree` | **None.** `TestPushFailureClasses` / "AWeftPushDefersUnderTheWriteLockAndTheNextCommitsPushLandsIt" (`pushclasses_integration_test.go:198`) pins the held-write-lock deferral, not the release before the push. |
| 9 | `replayWeftOntoUpstream` and `replayBoltOntoUpstream` keep the inlined early returns: no upstream, move-record stop, anchor stop, dirty deferral | These are pure extractions. The existing retry, push-class and replay tests reach them through the public push surface. **Covered as before.** |

**Findings**

1. **MEDIUM**, class `design`, at `internal/fabricengine/pull.go` in `lockWeftForReplay`.
   - The new weft lock order (push lock before weft write lock) has no test that fails on the old order.
   - The only lock-related test asserts both locks are free under a pause, which holds for either order.
   - A row could hold `fabric.push.lock` and run a diverged-weft `Fabric.Pull` in a goroutine. It would assert the weft write lock stays free (`LockFreeForTest`) once the pull reaches the wait, using a signal such as the moved weft tracking ref, as row 1 does.
   - Evidence: `pull_integration_test.go:357-391` and `pull.go` `lockWeftForReplay` (diff `pull.go` hunk at lines 461-486).

2. **MEDIUM**, class `design`, at `internal/fabricengine/pushclassified.go` in `retryBoltPush` and `retryWeftPush`.
   - Neither retry has a test showing it releases its write lock before `PushRebaseFree`, which is the change the entry asks for ("never hold … across a push").
   - A pre-receive hook on the test's bare origin could block until the test has checked the lock (`LockFreeForTest` on `board.lock` or `weft.write.lock`) while the second push runs. That would fail on the old code, which held the lock across the push.
   - Evidence: diff `pushclassified.go` hunks at lines 1017-1044 and 1118-1166; `boltpullfirst_integration_test.go:159-198`; `pushclasses_integration_test.go:198-230`.

3. **LOW**, class `design`, at `internal/fabricengine/pushclassified.go` in `retryBoltPush`.
   - The new order (fetch, then wait on the push lock, then try the write lock) has no row that fails on the old order.
   - The old code tried the write lock first and fetched under both locks.
   - No test shows the fetch running with no lock held, or the write-lock try coming after the push lock.
   - Evidence: diff lines 1128-1166; the Bolt test list in `boltpullfirst_integration_test.go`, which has no retry-order row.

Tool calls:
1. Grepped `boltpullfirst_integration_test.go` for fetch-failure and no-upstream rows, grepped the package tests for write-lock tests, and read `pull_integration_test.go:357-395`. My context lacked the existing test rows that cover the changed paths.
2. Grepped the package tests for deferral and write-lock row names, and for retry/`PushRecorded` test files, to find which tests reach the retries.
3. Read `pushclasses_integration_test.go:190-240` and listed every row of `boltpullfirst_integration_test.go`, to check what the weft deferral row and the Bolt rows assert.
