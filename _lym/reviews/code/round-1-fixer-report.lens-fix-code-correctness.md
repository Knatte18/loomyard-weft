```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1 and F2 changes (commit `e2eaa5a81`).

**LOW**: `internal/githubclient/githubclient_test.go`, new subtest "a held call whose caller deadline passed during the hold is ended only by the moved deadline", final assertion `!held || !errors.Is(err, context.DeadlineExceeded)`.

The subtest never checks that the moved deadline is what ended the call, so it passes when the call ends at the original, already passed deadline.

Evidence, traced from `transport.go:72-103`:
- Break line 80 to `context.WithDeadline(context.WithoutCancel(caller), deadline)`, so the deadline is not moved. The held context is already expired, `waitForEnd` returns `context.DeadlineExceeded`, `held` is true and the subtest passes.
- Break the held branch so it keeps `ctx = caller`. The result is the same.
- The first row's exact `sent == callerDeadline + heldFor` check catches both mutations, so the suite as a whole still covers them. The gap is only between this subtest's name and its assertion.
- The fake clock would allow an exact check: record the caller's deadline and require `time.Now()` after `RoundTrip` to equal it plus the hold. The hold is 1 ms of fake time here.

The rest holds on a step-through:
- **New subtest, normal path:** `Sleep` waits for the caller's 1 ms fake deadline and lifts the pause. `held` is about 1 ms, so the call goes out under the moved deadline and ends with `DeadlineExceeded`. A `writeRecord` failure calls `Fatalf` on the same goroutine that runs `RoundTrip`, which is valid.
- **F1 red-check:** with the `Canceled` filter removed, the subtest fails with `context canceled`, as the parent's run shows.
- **F2 upper bound:** both sides carry monotonic readings, and correct code cannot exceed the bound. The `rt.timeout+held` mutation failed as expected.
- **`writeRecord` extraction:** it behaves as the old inline body did, and `e.setLive` keeps its signature for its callers.
- **`transport.go`:** the mutations were restored; the tree was clean after the commit.

Tool calls: none.
