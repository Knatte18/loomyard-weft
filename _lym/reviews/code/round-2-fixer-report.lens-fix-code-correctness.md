```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 fix (bounded board write lock in `commitDirty`) through the fix-code-correctness lens.

No findings.

I traced these inputs through the changed code:
- **`Sync`.** It passes `fabriclayout.LockWaitUnbounded` (0), so `acquireBoardWriteLock` takes the `flock.AcquireWriteLock` branch. That blocks as before, and an acquire error is wrapped as `acquire write lock: %w`, the same as the old code.
- **`PusherSync` with the lock free.** The wait is `StatusPushLockWait` or a non-zero `PushLockWait`, never 0, so the call goes to `AcquireWriteLockWithin`. It returns the lock and `true`, and the commit goes ahead as before.
- **`PusherSync` with the lock held.** `AcquireWriteLockWithin` returns `nil, false, nil` once the wait runs out (`internal/lock/lock.go:71-72`). The error wraps `ErrPushLockBusy`, and `coalescePush` returns the step's error unwrapped (`coalesce.go:43-45`). `IsPushOwed` checks `errors.Is(err, ErrPushLockBusy)` (`pushanchored.go:51`), so the pusher treats it as owed.
- **`PusherSync` when the acquire itself fails,** for example on the tracked-tree refusal. The error is wrapped and is not owed, which matches the old behaviour of that error.
- **Callers.** `commitDirty` is unexported, and its one caller, `syncBoard`'s step closure, passes `lockWait`. `go vet ./internal/boardengine` passed, so no caller is broken.
- **The new test step.** The push lock is free during it, because the earlier step's `t.Cleanup` releases it when that subtest ends. The owed error therefore comes only from the write lock. With the bound reverted (`if true`), the step hung in `acquireBoardWriteLock` until the 30s timeout, so it fails with the defect in place.

I created no throwaway repositories and made no further tool calls.
