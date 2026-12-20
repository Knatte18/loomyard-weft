---
round: 1
focus:
  - "internal/shedverbs/loopwait.go deadLoopStop: the new `moved` test compares only current_producer, while LoopPIDRecord.inFlightAt also compares history length. Settle which step the detail names when the child finished rows and the status file is back on the producer it started at (a bounce or repeated row), and whether that meets the record's ask."
  - "internal/shedverbs/loopwait.go deadLoopStop: settle, for every status file a dead loop can leave behind (any state, between rows, moved by something other than the child), whether the status file's producer is really a step in flight and whether the clause saying the child moved the status file is true."
  - "Scope against the record's `What to do`: it also asks to check whether the `session state disagrees` warning (internal/shuttleengine/waitshadow.go) is expected for a weaver interrupted this way. The diff and commit message do not mention it; settle whether that item was answered or recorded anywhere."
  - "Other readers of the same 'step in flight' notion: loop.first_producer, status_moved, the interrupted record, step stderr, trace copy and OnStepOrphaned in loopExitStop and deadLoopStop all key on the pid record. Settle whether they, and the comments and docs describing them, agree with the new detail wording."
  - "Tests: internal/shedverbs/loopwait_test.go changes one expected string. Settle whether the cases cover what the new comment claims, and whether the integration-tagged assertion on the detail in loop_unix_integration_test.go was left unrun or still checks what it says."
---

Seed pass: no round has been judged. The diff is one commit touching `internal/shedverbs/loopwait.go` and its test.
The decision record holds only the imported goal; its Scope, Decisions and Rulings content is empty, so the goal text is the answer key.
