```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the `deadLoopStop` change in `internal/shedverbs/loopwait.go:744-759`.

**Cases run:**
- **Status file unreadable or missing.** `readStatusFile` returns a zero `Status`, so `status.CurrentProducer` is `""` and `moved` is false. The detail reads "step A was in flight". Correct: this is the old fallback.
- **Status file not moved (reads A, same history).** `moved` is false and the detail names A, with no clause. Correct.
- **Status file reads A with a longer history.** `moved` is false and the detail names A. Correct for a repeat or bounce back to A. A Stuck verdict that routes back to A also lands here: A finished in this child, and nothing new started. That wording was there before the diff, so I raise no finding on it.
- **Status file reads `""`.** `moved` is false and the detail names A. Correct.
- **Child skipped gated rows A→B and is calling B.** `moved` is true and the detail reads "step B was in flight under trace T, in a step child that started at A and moved the status file to B". Correct. This is the issue's case: `internal/shedengine/run.go:294-313` skips the rows, then calls the producer at :338.
- **Child finished its producer's verdict and routed the status to its OnDone or OnStuck row B, then died before the loop cleared `Child`.** `moved` is true and the detail says B "was in flight". B never started in this child: wrong. This is the finding below.
- **Trace id empty while moved.** The text reads "; step B was in flight, in a step child that started at A and moved the status file to B". It is well formed. Correct.
- **`hasChild` false.** The branch is skipped, as before. Correct.

**Findings:**

1. **MEDIUM, design.** Location: `internal/shedverbs/loopwait.go:747-758`, and the doc comment at :725-727.
   The detail names the status file's producer as in flight whenever it differs from the pid record's. A step child also moves the status file when it commits its producer's verdict:
   - a Done verdict goes through `persistRouted(def.OnDone, next, …)` at `internal/shedengine/run.go:506`, leaving the run `running` at the next row;
   - a Stuck verdict routes to `def.OnStuck` (:471).

   The child is still alive after that write, and the pid record keeps `Child` set until the loop records the child's exit. A loop killed in that window, such as by a machine stop, gets a stop that says "step B was in flight … moved the status file to B" for a row no process started. The row the child did run, A, already has its verdict in history. This is the same misreport class the task fixes, now pointing forward instead of back.

   The comment's claim at :726 ("its step is the one in flight") is false in that window. The stop can tell the two cases apart:
   - every history entry past `rec.HistoryLength` is `OutcomeSkipped`: the status file's row is the one in flight;
   - the last new entry is a verdict: the row the child called finished, and no step is known to be in flight.

   No test row covers a verdict-moved status file: the moved row at `internal/shedverbs/loopwait_test.go:838-842` writes history length 1 with no entry outcome to check.

Tool calls:
1. `grep` in `internal/shedengine/goto.go` and `run.go`: checked whether a goto can move the status file under a live child (it takes the run lock, :93-97) and where a verdict persists the next row (:471, :506). My context held only `run.go:270-399`.
