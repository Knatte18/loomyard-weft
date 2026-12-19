```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix added or changed.

1. **BLOCKING**: `reexecForPanic` sets `panicReexecRetryAt = Now()+d.probe`, and `tick` sets `passesHeld` from `panicReexecDue(now)`. After a failed re-exec, every timer-woken tick still holds all passes, so they are not released.
   - **Why:** `loop` always sleeps at least one probe interval after `reexecWhenIdle` (`wait = max(wait, d.probe, wakeFloor)`, `loop.go`). The next timer tick therefore has `now >= retryAt`: it holds the passes, retries, fails, and pushes `retryAt` one probe ahead again.
   - **Effect:** with a persistent failure (`errNoExecutable`, or a binary that stays broken), a pass can start only on a tick that a watch event or pass exit woke inside the interval. Before the fix, one failure released the passes for good.
   - **What the fix claims:** the `reexecForPanic` doc comment and the `passpanic.go` header say "the passes are released". `summary.md` says they are held again only "for that attempt".
   - **Test gap:** the new subtest "a failed panic re-exec releases the passes…" never ticks after the failure and never checks that a pass starts, so it passes with this defect.
   - **What closes it:** make the retry delay several probe intervals. Then add a tick after the failure to that subtest and assert that a run gets a pass.

No other findings. I traced these and they hold:
- The `LoopLockHeld` branch and read order. The dobby briefly taking the loop lock is covered by the waiter's `waitRedecide` path.
- The owed-mark write and retry.
- `gopanic.Group`, including its defer order and the deferred second `Wait` in `add.go`.
- The F6 send order.
- `RequireNoGoStatements`.

Tool calls:
- `grep` of the `Reexec` wiring in `dobbydeps.go` and `loop.go`: my context lacked how `Deps.Reexec` is wrapped. It is the bare `selfexec` method, plus `holdReexec` on the prime.
- `grep` of `waitLoopEnvelope` and `judgeSnapshot` in `loopwait.go`: my context lacked how a waiter reacts to a momentarily held loop lock.

I created no throwaway repositories.
