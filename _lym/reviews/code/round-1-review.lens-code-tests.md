```yaml
lens: code-tests
outcome: reported
```

Restating the task: code-tests lens. For each behaviour the diff adds or changes, I name the test that would fail if it broke.

**Per behaviour, the test that pins it**

1. **`HoldRemoteRefs` calls the wait hook with the lock path before it waits** (`internal/gitrepo/remoterefslock.go:51-56`). Pinned by `TestRemoteRefsLock_PullFetchesTheCommitPushedWhileItWaited` (`broadlocks_test.go:663`). Without the hook, `parkOnHeldLock` fails at its one-minute deadline (`broadrig_test.go:849-851`).
2. **`acquirePushLock` signals the wait** (`pushanchored.go:129`). Pinned by `TestPairPushLock_PushSendsTheCommitsMadeWhileItWaited` (`broadlocks_test.go:626`), through the same deadline. If the push decided before the lock that nothing was owed, it would return early and the test would fail at `broadrig_test.go:847-848`.
3. **`signalLockWait` extracted from `acquireHookedLock`** (`merge.go:41-50`). Pinned by `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` and by the existing `AwaitLockWaitForTest` users (`mergelock_integration_test.go:56`, `pull_integration_test.go:322`, `boltpullfirst_integration_test.go:215,589`, `lockwait_test.go`).
4. **`SetRemoteRefsWaitHook(nil)` removes the hook** (`remoterefslock.go:26-29`). No test, and nothing calls the setter with nil. It is a single trivial branch, so no finding.
5. **`AwaitLockWaitForTest` also dispatches remote-refs lock waits** (`export_test.go:1068`). This is test support, exercised by test 1.
6. **MergeIn re-reads both sides' starts under the lock.** The deleted `TestMergeIn_StartsAreReReadUnderLock` moves to `broadlocks_test.go:587`. Its preconditions that HEAD moved are dropped, but `commitFile` returns a new commit each time, so nothing is lost.
7. **Add flows:**
   - Pair wiring, `_lym` junction and mutations: `broadflows_test.go:196`.
   - Hook placed where `core.hooksPath` points through `GIT_CONFIG_GLOBAL`: `broadflows_test.go:234-245`.
   - Adopted-branch rollback, origin unchanged, archive tags unchanged: `broadflows_test.go:248`.
   - `_extra` wiring and the full mutation list from the deleted `TestAdd_WiresJunctionsEagerly` still have coverage in `unwire_test.go:42`, `scratchlink_integration_test.go:50` and `mutation_record_integration_test.go`.
   - A fresh add's rollback leaving no branch: `livestate_verbs_test.go:426-436`.
8. **Remove:** archive tag on origin, remote steps (teardown child) and branch deletions: `broadflows_test.go:293`. Unreachable origin with `ErrArchiveFailed` and the local tag kept: `broadflows_test.go:331`.
9. **Checkout:**
   - Switching both sides with the junction kept: `broadflows_test.go:375-388`.
   - Wiring-failure rollback deleting the records branch adopted from origin: `broadflows_test.go:390-420`.
   - The dropped "weft switch fails" row runs the same inverse action. The live-state matrix also holds "not half-switched" (`livestate_verbs_test.go:36-41`).
10. **Detach and restore:**
    - The refusal over an untracked file goes through `checkoutClean` (`broadflows_test.go:431`).
    - `CheckoutBranch` shares that helper (`detach.go:95-97`), so the dropped `CheckoutBranch` refusal row is held through it.
    - Restore, stale marker, and a marker naming no branch: `broadflows_test.go:444-468`.
    - The ignored-output and subpath-anchor rows are kept in `detach_integration_test.go`.
11. **Prune and cleanup:**
    - Dirty records worktree protected until forced, and an unowned directory kept: `broadflows_test.go:477-530`.
    - The dropped stray directory at a pair's task path: the core rule `AnUncoveredDirectoryAtAPairPathIsUnowned…` (`fabriccore/prune_test.go:91`) pins it as a rule. Only a registered linked worktree is ever removed, so losing the engine read loses no data.
    - Cleanup dry run and apply: `broadflows_test.go:532-560`.
12. **`builderCallCap` set to the measured total:** `TestEngineTests_StayWithinTheBuilderCallCap`, which the gate runs.

**Findings**

- **LOW, `consistency`.** `internal/fabricengine/broadflows_test.go:348`. `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/OriginUnreachable` builds the expected local archive tag name with `fabriclayout.ArchiveTagName`, the formula the code under test uses. A change to that formula moves the expectation with it, so the tag's name is never checked. The sibling subtest at `broadflows_test.go:317` uses the test-side literal `wantArchiveTag` (`pairbranch_archive_integration_test.go:26-28`). Fix: use `wantArchiveTag(slug, recordsTip)` at line 348 too.

No other behaviour lacks a pinning test.

**Tool calls**

1. `detach.go` 95-100, the `wantArchiveTag` definition, `livestate_verbs_test.go` 36-60 and a prune-coverage grep: the context lacked `CheckoutBranch`'s body, the helper's origin and the remaining checkout and prune coverage.
2. Greps of `livestate_verbs_test.go` and `prune.go`/`fabriccore/prune*.go` for Prune, `PairSlugs` and `Unowned`: the context lacked where the dropped stray-task-path prune case is still pinned.

I created no throwaway repositories.
