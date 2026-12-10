```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's code changes (F1 restored steps, F4 deadline renewal, F6 row patience).

- LOW — `internal/loomcli/parentpush_integration_test.go`, step `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`, the folded assertion `if err := f.deps(target).Parent.DoneWrite(run); err == nil || errors.Is(err, boardengine.ErrTaskNotFound)`.
  - **Summary:** no red check broke the code behind this assertion.
  - **Evidence:**
    - The first red run broke `settleOnOrigin`'s done-write path at `parent.go:291`. That break failed the step at its earlier landings assertion (line 632), so it never reached the DoneWrite assertion.
    - No run made `BoardDoneWrite` swallow a refused push or map it to `ErrTaskNotFound`.
    - Reading the code, the assertion should fail under such a break: the run's board entry exists, and the board origin's pre-receive hook refuses every push. But no gate output shows it.
  - **What to do:** break `BoardDoneWrite`'s error return once and run the step, or list this assertion in the fixer-report as not red-checked.

I found nothing else. What I traced:
- **F4:**
  - **Pusher first seen after the deadline:** it is killed and the deadline is renewed, so `continue` runs. Later scans either no longer list it, because a reaped or zombie process has no readable cwd, or reach the killed-only check a full patience later. The false failure is gone.
  - **Pusher killed alongside a plain process:** the plain process's kill moves out by at most one patience per pusher kill, and nothing else changes.
  - **`APlainProcessAfterItsPatience`:** unaffected, since its argv never matches `isPusherCommand`.
- **F6:** with the at-once kill in place, the cleanup returns right after the first scan's kill. With the kill removed, the red run failed at 10.03 s, against 10 s.
- **F1, steps 6 to 11:**
  - Each restored step failed under its targeted break: step 6 at line 490, steps 8 and 10 at lines 565 and 632, step 9 at line 602, step 7 at line 540, step 11 at line 658.
  - Shared state holds: `doneRun` and `doneTip` come from the adoption step, whose tip is on origin with the run done. Step 6 resets its empty commit. Steps 10 and 11 run after `makeBoardOriginRefusePushes`, as in the original order.
  - The green run passed all 12 subtests of the flow.

No changed signatures, so no callers to check. Throwaway repositories created: none.

Tool calls made: none; my context held every file and gate output I needed.
