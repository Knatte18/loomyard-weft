---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedverbs/loopwait.go:747
    summary: deadLoopStop names the status file's producer as in flight whenever it differs from the pid record's, but a step child also moves the status file when it commits its own row's verdict, so a loop killed after that write reports a row no process started as in flight, and the doc comment's claim says the same
    fix: "In deadLoopStop (internal/shedverbs/loopwait.go:747-758), tell a skip-moved status file from a verdict-moved one by the status file's last history entry. Name status.CurrentProducer as the step in flight, with the existing ', in a step child that started at A and moved the status file to B' clause, only when moved holds and the last entry of status.History has Outcome shedengine.OutcomeSkipped (shedengine is already imported in loopwait.go; a skip routes the run to the row the child then calls, internal/shedengine/entry.go:55-56 and run.go:294-313). When moved holds and the last entry is any other outcome, the child committed its row's verdict (internal/shedengine/run.go:465 and :506 persist the OnStuck or OnDone row) and started nothing after it: name no step as in flight and write instead '; step child under trace T started at A, finished a row and moved the status file to B' (trace part only when rec.TraceID is set). Use the last entry rather than entries past rec.HistoryLength, since appendOrFold (run.go:771-786) can fold a verdict into the previous entry without growing the history. Update the doc comment at loopwait.go:725-727 to state both cases. Add a row to the in-flight cause table in internal/shedverbs/loopwait_test.go beside StatusMovedByTheChild_StepFilesStillNamed that moves the status file to B with its last history entry of outcome done and expects the finished-row wording. The existing moved row must then write its last entry with outcome skipped, since setStatus (internal/shedverbs/loop_test.go:151) builds its history through historyOf (loop_test.go:142-148), whose every entry is producer A with outcome done; give the table a field for the last entry's outcome and write that status file with state.WriteJSON as setStatus does, rather than changing historyOf, which other tests share."
---

### [MEDIUM] A verdict-moved status file is reported as a step in flight

**Location:** `internal/shedverbs/loopwait.go:747`

**Issue:** The diff sets `moved` from the producer alone and then treats the status file's producer as the step in flight.
A step child moves the status file in two ways: it skips gated rows before calling a producer (`internal/shedengine/run.go:294-313`), and it commits its producer's verdict routed to `OnStuck` or `OnDone` (`run.go:465`, `run.go:506`).
Only the first leaves the status file's row in flight.
After the second, the child is still alive while it writes its record, and the pid record keeps `Child` set until the loop records the exit.
A loop killed in that window, as by a machine stop, now gets "step B was in flight … in a step child that started at A and moved the status file to B" for a row no process started, while A's verdict is already in history.
That is the misreport class the task removes, pointing forward instead of back.
The doc comment's line "Once the status file has moved to another producer since that child started, its step is the one in flight." states the same false claim.
The bounce case the focus raises, a child whose verdict routes back to the producer it started at, keeps the old "step A was in flight" wording because `moved` is false; it is the same window and the same root, a verdict mistaken for a step in flight, and the fix's last-entry test covers it only for a moved producer, which is why it is folded in here rather than raised apart.

## Rejected

- code-scope F1 (LOW, scope, bounce back to the starting producer): the same defect as F1, a finished verdict read as a step in flight; that wording predates the diff and the record's fallback is met in the reported skip case, so it is folded into F1's issue text instead of kept as a second finding.

## Focus walk

- `moved` against `inFlightAt`: settled under F1. A bounce or repeated row with the status file back on the start producer names that producer with no clause, wording unchanged from before the diff.
- Every status file a dead loop leaves: unreadable, missing, empty producer or unmoved keep the old wording; a skip-moved file is named correctly; a verdict-moved file is misnamed (F1). A goto cannot move the status file under a live child, since it takes the run lock. "moved the status file" is true in both child cases.
- The `session state disagrees` warning: answered in `_lym/landing/summary.md` under Design decisions; `internal/shuttleengine/waitshadow.go:1-2` and `:213` bear out that the session state is logged in shadow mode and the loop stands. No finding.
- Other readers: `AfterInterrupt`'s producer and `InterruptPolicyFor` read the status file's producer and now agree with the detail; `first_producer` is the pid record's producer and matches "started at"; `status_moved`, stderr, trace copy, interrupted record and `OnStepOrphaned` key on the child and its trace id, which is right for the same child.
- Tests: the changed row moves the producer with history entries of outcome `done` (`historyOf`, `loop_test.go:142-148`), so it pins the skip wording on a status file shaped like the verdict case, and no row separates the two. `loop_unix_integration_test.go:174` still holds, since its fixture seeds A and the helper child never moves the status file; the rubric's unrun list is `none`.
