---
round: 2
focus:
  - "What happens after a goal is reached: follow goalWorkOf (internal/dobbyengine/goalautonomy.go), tellReachedBudgets (internal/dobbyengine/reachedbudget.go), judgeGoal (internal/beamcli/startgoal.go) and RoundOf (internal/boardengine/goalround.go). Do auto, triage, task starts, limit notices and a new start all leave the work waiting for the operator, and do the spec, help, package doc and docs/overview.md say the same?"
  - "When an evaluation is due: in workWaits, newSinceEvaluation and startOf (internal/boardengine/goalround.go), can one be filed while a task of the project runs, can a run's work land without ever being evaluated, and can the project stand still with no further evaluation, for example after a check answered `not tried`, a park, or an open Sketch marked `can_wait`?"
  - "What RecordEvaluation (internal/boardengine/goalevaluation.go) accepts: is every note the evaluator files marked and tested by later evaluations, and do the progress count in progressed and a second answer call behave as the board entry and the orch's telling require?"
  - "Who is told when the work stops: does the orch learn that the final report is due, both when a limit holds open tasks and when a parked task is left, given contracts/orchrole/role-beams.md, ReadBeamLandBlockers, the limit's notice and the evaluation's result line?"
  - "On a hub with several machines: can more than one prime dobby file or tell an evaluation of the same project (evaluatedHere in internal/dobbyengine/goalevaluation.go, DobbyTasks in internal/battencli/dobbyreads.go)?"
---
