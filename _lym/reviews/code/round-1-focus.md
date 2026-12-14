---
round: 1
focus:
  - "Root cause: the record reports an intake note filed under batch on 2026-12-14 that reached no line for 40 minutes, as if a run in flight had filed it. Follow how the board stamps filed_by on a note the intake agent files (lym board, intakeagent launch, the environment it inherits) and how inFlight is computed in internal/beamcli/dobbytriage.go. Is that wait's cause identified, and does the diff remove it?"
  - "Dobby reach: markIntakeFiled reads d.geom.IntakeRecord and LineOwed is set by intakeStep. Which dobbies have a record path and run the intake, and what happens to an intake-filed note whose ParentBeam puts it under a beam's dobby rather than the prime's? Does it wait for the conclusion and then go as one line at once?"
  - "Which notes count as the intake agent's: markIntakeFiled in internal/dobbyengine/intake.go matches on a listed issue number and Created at or after StartedAt. Check it against what the intake agent actually writes on the notes it files (stencil and board verbs) and against notes others file while it runs."
  - "Line timing after the filer ends: trace every way an intake agent ends (finished report, no report, deadline, a failed post or conclude, an agent started by hand through lym board intake start) and the order of intakeStep and triageStep within a tick. Do its notes go together, at once, in one line under immediate and batch?"
  - "triageLineGoes in internal/dobbyengine/triage.go returns true for any fresh note with FiledByRun. Which fresh notes carry that mark besides those of a run that just ended (long-past runs, halted or paused runs that resume, failed posts, a note that became covered later), and does the behaviour for each match the record's Goal?"
  - "Coverage of 'a driver run or any other agent that files notes in a burst' from the record's Goal: enumerate the agents that file board notes and check which of them FiledByRun or the intake mark covers."
  - "Tests: do the changed and new cases in internal/dobbyengine/intake_test.go separate the new behaviour from the old (the at-once line under batch for a run's notes, the intake agent ending without a finished report, the cap under immediate), and does the renamed case still assert what its name says?"
  - "Text agreement: check docs/overview.md, internal/dobbyengine/doc.go, internal/dobbyengine/template.yaml, internal/beamsetting/beamsetting.go and any other stencil or help text on triage_cadence or filed_by against what the code now does."
---

Seeded from the decision record, the committed diff (one commit, fa1b9cc3d) and the two engine files it changes. The record has no Scope, Decisions or Acceptance criteria entries and no plan exists, so the Goal section is the whole answer key.
