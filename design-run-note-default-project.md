# Give a note from a run the project of its task

`run-note-default-project` · Task · enhancement, board · running · Code-Burler-Review

## Operator decision (2026-12-25)

A finding goes into the right project at once, in every project and not only in goal-driven ones.

## What was seen

`contracts/specs/loom-run-calls-spec.md` tells a run's agents to file other work as a note in the task's project.
Nothing holds them to it: the board takes a note with no project, and it then lands in the root.
`contracts/stencils/sampler/sampler-template-agent.md` tells its agent to file a note and names no project.

A note in the root is triaged at the prime's autonomy level and by the prime's dobby.
A bug in what a beam builds then never reaches the beam's own tasks.

## What to change

- When an agent of a run of this hub adds a note and the write names no `project`,
  the board gives the note the project of the run's task.
  `stampFiledBy` in `internal/boardengine/taskguard.go` already finds that task for `filed_by`.
- A write that names a project keeps it, and one that names an empty `project` leaves the note in the root,
  so that a finding about something else can still go where it belongs.
- A run whose task has no project, or whose project is done or gone, files as today.
- A run on a beam's own entry gives its notes that beam's project.
- The answer of the write names the project the board chose and how to choose another.
- State the rule once where agents are told to file notes, and have the sampler text follow it.

Notes that the operator or an orch files are not changed.
