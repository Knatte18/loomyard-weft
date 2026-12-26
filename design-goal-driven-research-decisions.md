# Decide the open points of goal-driven projects from the study

`goal-driven-research-decisions` · Note · feature, orch, workspaces

The study is in `docs/research/goal-driven-research.md`.
It finds that lym has the middle of goal-driven work, and lacks a goal with checks, a judge of the whole project, a way to try the built program and a total limit.

## Decided by the operator (2026-12-26)

- **`feature` work:** the approved goal counts as the yes for every `feature` task it needs. This is essential, since nearly all work in such a project is new features.
- **Research first, as a task of its own:** a dedicated research agent is more thorough than the research a Discussion does itself, so every goal project starts with one.
- **Then the interview:** a `motif` run with the interactive Discussion that exists, `motif.discussion.interactive`. It brings out as much as possible of what the operator wants and pictures. After it, the rest runs by itself.
- **The evaluation** is first tried as an ordinary task, before a new role is built.
- **Not one single cold agent run once as the evaluator:** each cold start finds a few new things, so it finds too little per run and can cause many heavy, costly loops.
- **When the goal is reached:** when every check passes. Other findings become notes. The operator did not object to this, but see the open point on the evaluator.
- **Limits:** a goal project has a budget. Its measure is open, since the orch may make many tasks and a "round" was not defined.
- **At a limit:** running tasks land first, and no new one starts.
- **Safety:** agents and what they build may run with the user's own rights for now. Tenter, which is being rewritten in its own repository, comes in later.
- **The end:** it waits for the operator's approval. Whether that goes through a pull request is set per project.
- **The game** for the demo is chosen later. It is a demo once everything is ready.

- **What the evaluation finds is filed as notes in the project**, never as tasks. The autonomy module with its agents, and the orch, make the tasks from them, as for any other note.

## Open

- **What the interactive Discussion lacks for a goal** (proposed): questions about what the operator pictures, such as look, feel, examples and what would disappoint; the checks and the budget in the record; and the operator, not the review, approving the record and getting its unclear points. Other `motif` runs stay as they are.
- **Changing a check after approval.** A goal can turn out not to be reachable within reason. The operator sees two ways: allow small deviations, "as good as", or send a knock-off, which leaves everything standing still if they sleep.
- **How the evaluation is built**, so that it finds much at once and does not loop.
- **What the budget counts.**
- **The order:** a hand-driven trial before the parts are built, or the parts first and the demo game as the first real use.

## Findings that change the design in `project-goal`

- A new beam has no dobby or orch of its own, so auto for that beam alone does nothing until it is adopted and started.
- The request for the next task covers fast-lane projects only.
  `[beam drained]` is the better start of an evaluation, but it ignores open notes.
- Built (`fcbd9f267`): a note a run's agent files with no project now goes into the run's project,
  so it no longer takes the prime's level from the root.
- A `motif` run can already interview the operator in the agent's pane, with `motif.discussion.interactive`; it is off by default.
- The full version is about four to six tasks, not one.
