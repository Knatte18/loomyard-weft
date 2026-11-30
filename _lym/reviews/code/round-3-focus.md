---
round: 3
focus:
  - "In internal/dobbyengine/severe.go (severeRun's covered and uncovered branches, the paused-listing branch of severeHalts, holdSevere, readRunStall, readQuestionStalls, chaseStall): for each stall kind (a settle: orch halt, a dead driver past its cap, an agent's open question) that first opens while a pause covers the run, from which time is the beam.halt_chase_min interval counted after the lift, including across repeated pauses and a pause no probe tick observes? Check against the Chases section of contracts/orchrole/role-autonomy.md and internal/dobbyengine/doc.go."
  - "In internal/dobbyengine/severe.go: does any pause bookkeeping kept in the persisted SevereState, or on each stall, survive and end correctly (compared in sameSevere, cleared on real end events), without delaying or repeating the chase, the severe post or the line to the orch for a stall that opens after a pause has lifted? Does internal/dobbyengine/severe_test.go cover a stall that first opens under a pause?"
---
