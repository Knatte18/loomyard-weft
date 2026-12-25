# Decide the open points of goal-driven projects from the study

`goal-driven-research-decisions` · Note · feature, orch, workspaces

Depends on: [`goal-driven-research`](design-goal-driven-research.md)

The study is in `docs/research/goal-driven-research.md`.
It finds that lym has the middle of goal-driven work, and lacks a goal with checks, a judge of the whole project, a way to try the built program and a total limit.

## Findings that ask for a decision

- **`feature` work:** the `feature-note` row leaves every `feature` task to the operator, also with auto on.
  May an approved goal count as the yes for the tasks it needs?
- **Changing the checks:** the beam's orch can amend the goal today.
  May only the operator change a check after approval, or the orch too, with a report?
- **When the goal is reached:** judges in published work were lenient or never agreed to stop.
  Is it reached when every check passes, whatever else the evaluating agent finds?
- **Limits:** no limit on rounds, total time or cost exists.
  Which apply to the first trial? Proposed: 4 rounds, 8 hours and 20 runs.
- **At a limit:** does work stop at once, or do running tasks land first?
- **Safety:** Claude agents and what they build run with the user's own rights, with no fence.
  Is that acceptable for a watched trial, and later at night?
- **The evaluating agent:** try it first as an ordinary task per round, which needs no code, or build the new role before any trial?
- **The end:** a new beam has `beam.pull_request: off`, and lands with no approval in code.
  Does the end always wait for approval of the beam's pull request?

## Findings that change the design in `project-goal`

- A new beam has no dobby or orch of its own, so auto for that beam alone does nothing until it is adopted and started.
- The request for the next task covers fast-lane projects only.
  `[beam drained]` is the better start of an evaluation, but it ignores open notes.
- A note a run's agent files with no project takes the prime's level, so with auto off there it never becomes a task.
- The full version is about four to six tasks, not one.

The report's section on the smallest first version describes a trial that needs almost no code.
