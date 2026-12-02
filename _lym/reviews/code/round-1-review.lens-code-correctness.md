```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches. I found no defects.

**Functions and branches run**

- **`gitrepo.SetRemoteRefsWaitHook`**
  - With `nil`, it stores nil and later loads skip the hook. Correct.
  - With a non-nil hook, it stores a pointer to its own copy. Correct.
- **`gitrepo.(*Repo).HoldRemoteRefs`**
  - With no hook installed, it behaves as at base (Admit, acquire, release closure). Correct.
  - With a hook installed and the lock free, the hook fires and the acquire succeeds. It fires even though nothing waits, which is harmless: the dispatch acts only on a registered path. Correct.
  - If `CommonDir` fails, it returns before Admit and the hook never fires. Correct.
  - If the acquire fails after the hook fired, `leaveGate` still runs. Correct.
- **`fabricengine.signalLockWait` / `acquireHookedLock`**
  - The split gives the same behaviour as base: the hook runs, then `AcquireWriteLock`. Correct.
- **`fabricengine.acquirePushLock`**
  - Unbounded, bounded and zero waits each signal before the lock call. A bounded wait that runs out signals once and reports not acquired. Correct.
  - Called through `HoldPairPushLock`, it signals the holder's own acquire before any test registers that path, so nothing fires. Correct.
  - Its other callers (`coalesce.go:105`, `pushanchored.go:402`) now signal too. None of the existing waiter tests registers those paths in a way that would fire early: `boltpullfirst_integration_test.go:215` registers the board push lock, which `pushclassified.go:1132` takes, and `takeoverrun_integration_test.go:202` only checks those paths are free. Correct.
- **`AwaitLockWaitForTest` dispatch**
  - Under `sync.Once` it installs the same closure in both hooks. Each fire calls `LoadAndDelete`, so it closes only the channel registered for that path, and only once. Parallel tests' hubs have distinct common dirs and lock dirs, so no cross-signal is possible.
  - A path is never registered before its test's own hold, so the holder never fires its own waiter. Correct.
- **`parkOnHeldLock`**
  - It registers before the goroutine starts, so no signal is missed.
  - If the verb returns before waiting, the `Fatalf` reads `verbErr` after `close(finished)`, which is race-free; cleanup then releases once and receives from the closed channel.
  - On the one-minute deadline it calls `Fatalf`, and cleanup releases and waits for the verb.
  - On the normal path, release is guarded by `sync.OnceValue`, so the second call at cleanup is a no-op. The result variables are read only after `<-finished`. Correct.
- **`refAt`**
  - A missing ref exits 1 and returns "". An annotated tag is peeled by `^{commit}`.
  - Called as `refs/tags/` with an empty name (an empty `entry.ArchiveTag`), rev-parse exits 128 and the test fails through `Fatalf`. That is still a failing test after the preceding `Errorf`. Acceptable.
- **`requireStands`, `requireJunction`, `requireMutations`**
  - A wanted entry with an empty target matches any entry of its kind.
  - Any `Lstat` error other than not-exist fails the test. Correct.
- **`TestAdd_…`, hooksPath subtest**
  - When `GIT_CONFIG_GLOBAL` is unset or points at a missing file, it appends to empty content.
  - `t.Setenv` is legal because neither the subtest nor its parent calls `t.Parallel`. Sequential top-level tests finish before the parallel ones resume, so the env change touches no other test. Correct.
- **Rollback subtest**
  - It holds a tracked `_lym/blocker.txt` on origin's branch, so wiring fails after the adopt.
  - It asserts origin's tip and the archive tags as they were before, on both the local and origin side. Correct.
- **`TestRemove_…`**
  - With remote set, it commits a records tip that is not pushed, so the archive tag must carry it.
  - With origin unreachable, it checks the `ErrArchiveFailed` wrap and the local tag. Correct.
- **`TestCheckoutAndDetach_…`**
  - After the failed checkout, the prime's `_lym` stays a real directory. The later detach steps use a separate pair, so this has no effect. The order of refusal, detach, restore, stale marker and missing branch is consistent. Correct.
- **`TestPruneAndCleanup_…`**
  - In the dry run, the `--force` text is checked only when applying. In the forced run, the user file is checked before `continue`. The records branch survives the forced prune and Cleanup then reports it. Correct.
- **Lock tests: merge, pair push, remote-refs**
  - In each, the lock path the test registers is built the same way the verb builds it.
  - The competing commits land before release, and the verb reads or fetches them only under the lock. Correct.

**Findings**

None.

**Tool calls**

1. Listed the `acquirePushLock` and `acquireHookedLock` call sites and read the existing waiter tests in `takeoverrun_integration_test.go` and `boltpullfirst_integration_test.go`. My context did not show whether the new `signalLockWait` in `acquirePushLock` could fire early for an existing test that registers a push-lock path.

I created no throwaway repositories.
