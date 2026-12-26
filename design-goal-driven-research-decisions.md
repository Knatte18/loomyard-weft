# Decide the open points of goal-driven projects from the study

`goal-driven-research-decisions` · Note · feature, orch, workspaces

The study is in `docs/research/goal-driven-research.md`.
It finds that lym has the middle of goal-driven work, and lacks a goal with checks, a judge of the whole project, a way to try the built program and a total limit.

## Decided by the operator (2026-12-26)

- **`feature` work:** the approved goal counts as the yes for every `feature` task it needs. This is essential, since nearly all work in such a project is new features.
- **Research first, before there is a goal project:** a dedicated research agent studies the idea and judges whether it is feasible as a goal project. It can run from anywhere, in a project or on `main`, so the operator does not wait for it. A dedicated agent is more thorough than the research a Discussion does itself.
- **Then the operator judges the result.** On a yes the goal project is made, and it starts with the interview, which builds mostly on that research.
- **The research is not committed to the code repository.** That holds what is; what is to become, and working notes, belong on the records side. The operator suggests the project description as its place.
- **Then the interview:** a `motif` run with the interactive Discussion that exists, `motif.discussion.interactive`. It brings out as much as possible of what the operator wants and pictures. After it, the rest runs by itself.
- **The evaluation** is first tried as an ordinary task, before a new role is built.
- **Not one single cold agent run once as the evaluator:** each cold start finds a few new things, so it finds too little per run and can cause many heavy, costly loops.
- **When the goal is reached:** when every check passes. Other findings become notes.
- **Limits:** a budget of hours, runs and evaluations, set in the interview. The orch makes as many tasks as it wants between two evaluations.
- **At a limit:** running tasks land first, and no new one starts.
- **Safety:** agents and what they build may run with the user's own rights for now. Tenter, which is being rewritten in its own repository, comes in later.
- **The end:** it waits for the operator's approval. Whether that goes through a pull request is set per project.
- **The game** for the demo is chosen later. It is a demo once everything is ready.

- **What the evaluation finds is filed as notes in the project**, never as tasks. The autonomy module with its agents, and the orch, make the tasks from them, as for any other note.

- **The five proposals of 2026-12-26**, answered with "Ok" in chat:
  - The evaluation marks each note as needed for the goal or as one that can wait. Only the first become tasks before the goal is reached.
  - It makes one broad search, with several agents at once. After that only that list and the fixed checks are tested again.
  - Each check is a must or a should. The orch may accept "as good as" on a should when an independent agent agrees, and the final report names it. A must that cannot be reached gives a knock-off that holds only that part.
  - The budget is the one above, and two evaluations in a row with no progress also stop the work.
  - The parts are built first, and the demo game is the first real use.

## Open

- **Where the research is stored** (proposed): as a record on the research entry of the board, as a motif run stores its decision record on its entry and lands no code. The project body gets the conclusion and a pointer, since every run under a beam project reads the project record, and a whole report there would be read each time. A plain project takes edits of its body. The body locks once the project is a beam whose run has begun its project record; from then on changes go through `lym loom decision add`.

- **What the interactive Discussion lacks for a goal** (proposed): questions about what the operator pictures, such as look, feel, examples and what would disappoint; the checks and the budget in the record; and the operator, not the review, approving the record and getting its unclear points. Other `motif` runs stay as they are.

## Findings that change the design in `project-goal`

- A new beam has no dobby or orch of its own, so auto for that beam alone does nothing until it is adopted and started.
- The request for the next task covers fast-lane projects only.
  `[beam drained]` is the better start of an evaluation, but it ignores open notes.
- Built (`fcbd9f267`): a note a run's agent files with no project now goes into the run's project,
  so it no longer takes the prime's level from the root.
- A `motif` run can already interview the operator in the agent's pane, with `motif.discussion.interactive`; it is off by default.
- The full version is about four to six tasks, not one.
