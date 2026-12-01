```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check (fix-code-correctness) of the F1 change set. I found one LOW issue.

**LOW: `internal/testkit/farmkit/farmkit.go`, `start`**

If a listener ends before it writes any state record, its error is lost.

- **Which failures:** `ErrRunning`, a failed `MkdirAll` of the farm directory, a failed `Register` or a failed lock.
- **What happens:** `farmkit.WaitState` calls `holds` only when `found` is true. The `<-done` check inside `holds` therefore never runs. The test waits the full minute and fails with "state never held what the test waits for; last = …, found false", without the `Run` error.
- **Leak:** that failure is a `t.Fatalf` inside `WaitState`, before `t.Cleanup(stop)` is registered. The context is never cancelled and the goroutine is never joined.
- **Before this change:** `StartListener` registered the cleanup first and reported the `Run` error with `t.Errorf`.
- **Fix:** register `t.Cleanup(stop)` before waiting, and have the wait loop watch `done` whether or not a record exists.

No other findings. I traced these and found no wrong result or broken caller:

- the `farmRerunCause` extraction against the old switch;
- the `DownReason` move;
- the `-test-slots` flag;
- the `dialer.unpack` removal;
- the callers of `startListener` and `waitState`;
- the rows that share one rig and their cleanups.

I did not break any code to re-check that the new tests fail; that rests on the red-check runs already in context.

Tool calls: 1. `GOOS=windows go vet` on `farmkit`, `farmlisten`, `gatecli` and `farmserve` (clean), because my context only had Linux vet results and untagged tests now import `farmkit`.
