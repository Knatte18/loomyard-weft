```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check (fix-code-correctness) of the code the fix changed.

**Findings**

1. **MEDIUM**: `internal/shuttleengine/deadline.go`, `watchDeadline` / `deadlineSessionLine(run.deadline)` (the F4 clock time combined with the F5 re-warning). After a machine sleep, the typed line can name a stop time that is earlier than the real stop, and even already in the past.

   Evidence:
   - `createdAt` is `clk.Now()` (`run.go:813`, `attach.go:322`) and `realClock.Now` is `time.Now()` (`wait.go:150`), so `run.deadline` carries a monotonic reading.
   - `Sub` and `After` therefore compare monotonic time, which on Linux does not advance during suspend.
   - `observePause` (`wait.go:502`) also adds the slept time S to the deadline. The loop therefore stops the run at wall time start+timeout+2S, while `run.deadline.Format` prints start+timeout+S.

   Concrete case: timeout 3h, lead 15m, sleep 1h after the first warning. `deadline.Sub(warnedFor)` is 1h, which exceeds the lead, so the watch resets. The re-warning fires when the monotonic time left is 15m, at wall time start+4h45m, and names start+4h, 45 minutes in the past. The old duration wording read correctly here, because it came from the same `Sub` that stops the run.

   `fakeClock` times carry no monotonic reading, so the sleep rows (`wantStopAt` "12:07:00 UTC" and "12:09:00 UTC") cannot show this.

   The doubled grant after a sleep predates this change. Printing that wall reading is new with this fix. A change that holds either way is to format `now.Add(run.deadline.Sub(now))`, using the `Sub` result taken before rounding. This gives the wall time at which the loop's own comparison will fire, and the fake-clock rows keep their values.

**No finding from the other paths I stepped through**
- The retry spacing on both the success and error paths of `sendWithin`.
- The reset condition with the line typed and not typed, and while the run is covered.
- A failing notifier.
- An empty `LimitKey`.
- The callers of `deadlineSessionLine`.
- Each new row against its defect: spacing removed, `typed` set on failure, the `covered` check dropped, the reset keyed on `typed` or removed, and the key branch removed. Each of these changes an asserted time or string. I traced this by reading; I did not run any mutation.

**Tool calls**
- grep for `realClock`, `sendNeedle` and the deadline assignments: my context did not show how the real clock builds `run.deadline`.
- grep for `createdAt` and `Round(0)`: needed to know whether the monotonic reading is stripped before the deadline is built.
