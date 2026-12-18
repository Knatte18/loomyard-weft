---
round: 1
focus:
  - "internal/battenshed/innerrun_resumestop.go, restepStopKey and resumeRestep: does the once-per-halt key (with the spawned and attempts state kept in the memory record) tell a second beam stop of the same child apart from the first? Trace what an interrupted stop appends to the child's history, and what happens when no pass observes the child running between the two stops."
  - "resumeRestep and the Spawn seam in internal/battencli/wire.go: for a failed child, does the bootstrap actually re-step the run, for a Go-driven and for an llm-driven child? Settle what a success return guarantees before `spawned` ends all further attempts, and how ErrChildNotParked or ErrChildDriverBusy arise here."
  - "driverAtWork against the goal's scenario: when the caller that reported the dead loop is, or leaves behind, a driver strand that reads live or retiring, or holds a child lock, does the run ever get re-stepped, and how often does the dobby give passes while it waits?"
  - "HaltQuiet in internal/battenshed/innerrun_haltquiet.go with childHaltQuiet and the dobby's pass selection: is a pass given for every owed resume re-step, including the first pass after the failure, when the binary re-step is off, not due or handed back, when the halt notices or revive are unfinished, and after attempts run out?"
  - "Halted-arm ordering in internal/battenshed/innerrun.go: what do the early return before the revive, the `ownedBy`, pause and cap guards, and the interaction with the binary re-step do in one Call? Can both re-steps spawn for the same halt, and does skipping the revive or notices on a spawning check lose anything?"
  - "shedverbs.ResumeStopFailure in internal/shedverbs/loopenvelope.go: do all writers of a failed status for a resumable lym end produce the matched clause, including the path a caller outside a Go driver takes, and can any other failure's error text contain it?"
  - "Tests and claims: which behaviours stated in the commit body and _lym/landing/summary.md (retiring strand, held run lock, owned-elsewhere, before-revive ordering, memory persistence across a restart, the battencli wiring) does a test in the diff actually pin?"
---

Seed for round 1, drawn from the decision record's goal, the committed diff and the landing summary.
The entries name open questions only; none has been judged.
