---
round: 2
focus:
  - "internal/dobbyengine/module.go#moduleTick and internal/autonomyengine/intake.go#runIntake, with internal/intakeagent/agent.go#Start: can a timed intake start replace an intake record whose strand ended but which the dobby has not concluded, and does a test pin the answer?"
  - "internal/beamcli/dobbyautonomy.go#dobbyAutonomyModule: which orch gets the triage, sweep and triage-conclusion mail while the autonomy module runs, does the decision record ask for that, and do docs/overview.md (the triage-line routing text) and internal/beamcli/doc.go state the same rule?"
  - "internal/autonomyengine/handover.go#handTriage and internal/dobbyengine/triage.go#postTriage: on a worktree-level refusal, what does the mailed quote ask for under the operator verdict, do tests pin that wording and verdict, and was any earlier assertion loosened without the trailer the repository asks for?"
  - "contracts/orchrole/role-intake.md, internal/beamcli/doc.go and the header comment of contracts/stencils/beam/beam-template-intake.md: do they match who starts the intake and triage agents, and which mail carries each report at each autonomy level?"
  - "internal/autonomyengine/intake.go#runIntake with internal/boardcli/intakestart.go: when the intake agent fails to start after a listing, is the orch still told of the issues waiting for vetting?"
  - "internal/autonomyengine/tidy.go#handTidy: what is mailed when the same tidy report is handed again after a mail that went out, and does that agree with the decision record?"
---
