# Decide the open points of goal-driven projects from the study

`goal-driven-research-decisions` · Note · feature, orch, workspaces

The study is in `docs/research/goal-driven-research.md`.
It finds that lym has the middle of goal-driven work, and lacks a goal with checks, a judge of the whole project, a way to try the built program and a total limit.

## Decided by the operator (2026-12-26)

- **`feature` work:** the approved goal counts as the yes for every `feature` task it needs. This is essential, since nearly all work in such a project is new features.
- **Research first, before there is a goal project:** a dedicated research agent studies the idea and judges whether it is feasible as a goal project. It can run from anywhere, in a project or on `main`, so the operator does not wait for it. A dedicated agent is more thorough than the research a Discussion does itself.
- **Then the operator judges the result.** On a yes the goal project is made, and it starts with the interview, which builds mostly on that research.
- **The research is not committed to the code repository.** That holds what is; a study of whether something future can be done belongs on the board.
- **It is stored as a `dossier` note on the board**, a new note type with handle D. The run lands no code, and its entry becomes the dossier when it is done, as a motif run's entry becomes a Sketch.
- **It runs as a darn task with a new profile, `groundwork`.** The line to `research`: a report that keeps its value after the decision is `research` and goes to the code repository; one that answers whether something can and should be built is `groundwork` and becomes a dossier; in doubt `research`. A goal project always starts with `groundwork`.
- **A dossier's life:** triage makes no task of it, since the operator judges it. On a yes, the project body gets the conclusion and a pointer, never the whole report, since every run under a beam project reads the project record; the interview reads the whole dossier, and it stays until the project is done. On a no, it is deleted. An idea that is no goal project can use it too, and a yes then becomes an ordinary task or project.
- **Then the interview:** a `motif` run with the interactive Discussion that exists, `motif.discussion.interactive`. It brings out as much as possible of what the operator wants and pictures. After it, the rest runs by itself.
- **The interview gets three additions for a goal project**, while other `motif` runs stay as they are: questions on what the operator pictures, such as look, feel, examples and what would disappoint; the checks, each a must or a should, and the budget in the record; and the operator, not the review, approving the record.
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

## Proposed tasks, waiting for the operator's yes

1. Profile `groundwork` and note type `dossier`. Stands alone.
2. The goal on a project: its checks, the budget as fields that code reads and holds, and the approved goal as the yes for `feature` tasks in that project.
3. The goal interview, with the three additions. After 2.
4. The start: on the approval, one step gives the project its own beam, dobby and orch, with auto on for that beam alone. After 2.
5. The evaluation: when the work runs dry it starts as an ordinary task with a fixed brief, files marked notes, and settles whether the goal is reached, stuck or out of budget. After 2 and 4.

## Findings that change the design in `project-goal`

- A new beam has no dobby or orch of its own, so auto for that beam alone does nothing until it is adopted and started.
- The request for the next task covers fast-lane projects only.
  `[beam drained]` is the better start of an evaluation, but it ignores open notes.
- Built (`fcbd9f267`): a note a run's agent files with no project now goes into the run's project,
  so it no longer takes the prime's level from the root.
- A `motif` run can already interview the operator in the agent's pane, with `motif.discussion.interactive`; it is off by default.
- The full version is about four to six tasks, not one.
