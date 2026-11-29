```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fix's changed code.

**Finding**

**MEDIUM.** Changed text: `TestBolt_PushRecordedRetryHoldsTheBoardWriteLockForTheReplayAlone` (`internal/fabricengine/boltpullfirst_integration_test.go`), the first `LockFreeForTest` assertion.

The test can pass while the retry still try-acquires the board write lock before the push lock, which is part of the order F8 asks to pin.

Evidence:
- The test waits only for `@{u} == upstream`, then checks the write lock at once. The ref moves while `repo.Fetch()` is still running, since `Fetch` runs `git fetch` and then a second `fetch --prune` (`gitrepo/pull.go`).
- Take the defect "fetch with no lock, `TryAcquireWriteLock`, then `AcquireWriteLock(pushLockPath)`". The assertion can run before the retry has reached the try, find `board.lock` free and pass. The second assertion also passes if the write lock is released before the push.
- The run against base code failed only because base never fetches while the push lock is held (it timed out at line 237). That run does not exercise this variant.
- The fixer closed the same race for the weft test with the lock-wait seam. Taking `retryBoltPush`'s push lock through `acquireHookedLock` and waiting on `AwaitWeftLockWaitForTest(t, pushLockPath)` would make this deterministic too.

I traced the rest and found nothing wrong:
- **Merge fetch and sync:** `fetchForSync` and `readSync` behave correctly with no upstream, a failed fetch, a pruned upstream and a failed upstream read. `JudgeSync` returns `SyncNoUpstream` for the first.
- **Merge flow:** the new case sits before every locked read. `MergeRule`'s only engine caller is `runMerge`.
- **Lock hook:** `acquireWeftWriteLock` keeps its callers, and the hook's waiters are keyed by path.
- **New tests:** the weft pull and weft push tests assert at deterministic points. The hook helper's 30 s bound exceeds the 20 s poll deadline, and cleanup order is sound.
- **Docs:** the F7 sentences match the code.

Tool calls:
- One `grep` for other users of `MergeRule`, `FieldMergeSync` and `lockWaitHook`: my context did not show the callers outside the files read.
