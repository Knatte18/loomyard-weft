# Give a project a goal with checks and a budget that code holds

`project-goal-and-budget` · Task · feature, board, dobby, orch · draft

Depends on: [`groundwork-dossier`](design-groundwork-dossier.md)

Decided by the operator on 2026-12-26.
The project's body holds the whole design this is a part of.

## The goal

- The project's body states the goal and the checks under fixed headings, so each run in its beam reads them in the project record.
- Each check has an id, is a must or a should, and is either a command with an expected result or something to do in the program and see.
- Only the operator changes a check once the goal is approved.
  The orch may accept "as good as" on a should when an independent agent agrees, and that is recorded for the final report.

## The budget

- Typed fields on the project hold it: hours since the approval, runs started and evaluations.
- Code counts them and holds them, not the orch.
- At a limit, running tasks land first and no new one starts; the orch and the operator hear which limit it was.
- The orch makes as many tasks as it wants between two evaluations.

## The approval

- The operator's approval of the goal is recorded on the project, and only the operator gives it.
- While it stands, it counts as the operator's yes for each `feature` task and note in that project:
  the `feature-note` row then answers `orch` for them, in the triage, the draft offers and the release alike.
- It opens the row for no entry outside the project.

A project with no goal works as today.
