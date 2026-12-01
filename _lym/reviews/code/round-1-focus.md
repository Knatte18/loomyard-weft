---
round: 1
focus:
  - "internal/driftengine/spawn.go and spawn_test.go: the start window pauses while a gate wait record names the child and restarts after it leaves the queue. Settle whether a child that never leaves the queue, a stale wait record, or a record read error can wait forever or end a healthy child. Settle that the one retry cannot start two live children, and that every exit path ends the missed child through runproc."
  - "internal/shedadapters/multillm.go, gateattempts.go, internal/stopclass/stopclass.go, internal/sheddriver/*, internal/shedengine/producer.go, internal/shedrecipe/entries_darnwrite.go, entries_gate.go: the gate-parent Stuck cause for an exhausted drift gate on a writer row. Settle that the driver hands the stop back at Darn-Write, so the run stays blocked where `lym drift amend` is admitted, and that a non-drift gate or a non-writer row keeps the old gate-attempts behaviour. Settle that the stop class table and the recipe agree."
  - "contracts/stencils/drift/drift-template-judge.md, loom-fragment-loosened-check.md, loom-rubric-code-review.md: the rule that a renamed or split successor in the same file carries the check. Settle that no previously stated rule is dropped or weakened, such as the carried_by rule for a carrier in another file and the trailer requirement for a real loosening. Settle that the three texts say the same thing."
  - "Commit trailers: check each Root-Cause trailer in the range names the defect the diff removes. Check that a commit whose test assertions or limits changed carries a Loosened-Check trailer where one is needed."
  - "Test coverage of the new behaviour in spawn_test.go, multillm_test.go, entries_darnwrite_test.go and driverules_test.go. Settle that each test asserts an independent literal and not a value the code computes, and that each new behaviour has a test. Check that daemonwakeups_test.go and pattern/PATTERN-daemon-wakeups.md change in step with the code they describe."
---

Seed focus only; the decision record holds the board entry alone, so the three issue sections are the measuring stick.
