Task: check the correctness of the changed code in `piecer.go`, `piecer_test.go` and the other fixed files, through the fix-code-correctness lens.

**Findings**

1. **LOW**: `settlePiecer`'s new `case !pastDeadline:` (F7) has no test.
   - The only changed row is `AVerbTheTableDidNotOpenHandsTheStopOn`, which now advances the clock 11 minutes. That row only shows a hand-on at or past the deadline.
   - Delete `case !pastDeadline:` and the row still passes, because the deadline has already passed. No test fails if a mid-write unreadable verdict is handed on early.
   - Starting from `written && err != nil` before the deadline, the new code leaves the piecer running. Without the case, it escalates a stop the piecer was about to settle, which is the F7 defect.
   - A row with an unreadable verdict, no clock advance and the piecer still in flight would close it. The fixer wrote no regression row for this behaviour.

2. **LOW**: `sendOwedLine`'s probe-tick counting (F1) has no test.
   - `piecer_test.go` has no row where `Orch` or `Post` fails. Removing the `if !d.probeDue { return }` guard, or the `if d.probeDue` in `settlePiecer`, breaks no test.
   - The defect is a stop handed on being dropped after three fast ticks, which loses a run's stop for good.
   - No test fails if it returns.

3. **LOW**: F5's `Delivery = DeliveryBatched` on a failed settle line is untested.
   - Reverting it to `DeliveryWake` breaks no test, since `piecerFake.events` records the delivery but no row makes the send fail.
   - The new behaviour is correct as written. Whether the batched report lists an event recorded as batched when `lym-settle` is not in `beam.orch_wake_batched` is not visible in my context.

**Traced with no defect found**

- **`settlePiecer`** (all three inputs traced; the third is the unwritten verdict past the deadline):
  - Settled verdict: strand stopped, then `dropPiecer`; on a write error it returns before `recordPiecerSettle`, so no duplicate event, and the next tick retries.
  - Escalate verdict: hands the stop on at once.
  - Unreadable verdict past the deadline: `case written` hands on with `err.Error()`. `err` is non-nil there, because the earlier `written && err == nil` cases take the readable ones.
  - Unwritten verdict past the deadline: falls to `default` and hands on.
- **`dropPiecer`'s new `error` return:** every caller either checks it (`settlePiecer`) or discards it with `_ =` (the callers in `handOnPiecerStop` and `sendOwedLine`). Each discarding caller was already tolerating a failed drop. It still compiles, as the gate showed.
- **`sendOwedLine`:**
  - A failed send on a non-probe tick warns and returns without counting.
  - A failed send on a probe tick increments `Attempts`, drops at three, and otherwise persists the count.
  - The next probe tick re-reads the stored `Attempts` through `piecerStep`.
- **`recordPiecerSettle`:** the batched path returns early on success. On the fallthrough, `Delivery` starts as wake and becomes batched on a send error. With `RecordEvents` nil it records nothing.
- **F2 rows:** the fixer's red-check, adding `stallKindHalt` and `stallKindQuestion` to `piecerStallKinds`, failed both new rows, and the first row passed before and after. The per-subtest `newSevereHarness` and `wirePiecer` give parallel-safe fixtures. `p.timeoutMin` is set before the first tick.
- **Other edits:** `unnamedBeamKeys` compiles because `PiecerKey` and `PiecerTimeoutMinKey` exist in `beamsetting.go`. The doc and stencil edits touch no code.

Tool calls: none. My context already held every changed file and the gate and red-check output.

Throwaway repositories created: none.
