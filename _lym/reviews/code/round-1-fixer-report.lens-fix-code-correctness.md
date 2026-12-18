```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

Lens fix-code-correctness covered only the `internal/shedengine/run.go` change in `Run` and `Step`. The other three edits are comments and the change description, so there is no code path in them to run.

- **Signature:** `lock.AcquireWriteLockWithin(path, wait)` returns `(*FileLock, bool, error)`, the same shape as `TryAcquireWriteLock`. Both call sites still bind `runLock, locked, err` and keep the `!locked` refusal, so they compile and behave the same on the success path.
- **Held lock:** `AcquireWriteLockWithin` returns `(nil, false, nil)` once `wait` runs out, so a held lock still gives `ErrShedBusy`, now after at most 250ms.
- **Failure:** both functions run `refuseTrackedTree` first and pass its error through, so an error from the lock call still takes the wrapped-error branch.
- **Callers:** the signatures of `Run` and `Step` are unchanged, so no caller is affected. The only difference is a bounded 250ms wait before the busy refusal. The gate's tier0, tier1 and guard runs passed on the changed tree.
- **Tests:** the fix added none. I did not check whether an existing test pins an immediate busy refusal.

No throwaway repositories created.

Tool calls (1 of 6):
1. Read `internal/lock/lock.go` lines 25-70, to confirm the return shape and not-held semantics of `AcquireWriteLockWithin`, which my context had only from the review.
