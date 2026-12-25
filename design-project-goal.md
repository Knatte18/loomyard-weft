# Work a project towards a goal, driven by its beam's orch

`project-goal` · Note · feature

## Operator decision (2026-12-25)

This is a note: the operator plans it with the orch once the study is in, and much is still to be found out.
It becomes tasks only on their word.

The operator settled these points of the design:

- The goal belongs to a project, which states it clearly.
- The orch of the project's beam drives the whole of it.
- An independent agent decides whether the goal is reached: it evaluates the result and writes a report.
  The report may stand on the board.
- When the project runs dry, the evaluating agent starts, in place of today's request to the operator for the next task.
- A bug found on the way in what the project builds is filed in the project, never in the root.
  Auto mode then makes tasks of it as it does today.
- The project must run by its goal while auto is off for the rest of the repository.

## The study

The study is in: `docs/research/goal-driven-research.md`.
The note `goal-driven-research-decisions` holds the decisions it asks for and the findings that change the design below.

## Aim

The operator gives one prompt with a goal, such as a small game, and lym works for hours until it is reached, with no manual step on the way.
Today the orch asks the operator for the next task when a project runs dry.

## What exists already

- The dobby starts, follows and lands the tasks, and the orch takes the decisions.
- Auto is already set per beam: `hubgeom.Autonomy` reads the beam's own `beam.autonomy` first, then the beams above it, then the prime's.
  A self-driven beam has its own dobby, orch and autonomy module, and the module reads the level of its own worktree.
- `beam.autonomy_cells` in the beam's own `beam.yaml` overrides single rows for that beam alone.
- `contracts/specs/loom-run-calls-spec.md` tells a run's agents to file other work as a note in the task's project.

## What is missing

- The goal on the project, with its checks and limits.
- The evaluating agent, and its start when the project runs dry.
- The report on the board, and the next round made from it.
- The stop rules.
- Filing in the project is an instruction only, and `contracts/stencils/sampler/sampler-template-agent.md` does not name the project.
  Proposed: a note a run's agent files with no project gets the project of the run's task, in code.

## Proposed, for the Discussion to settle

- **The goal on the project:** what is to exist at the end, checks that can be run, and a limit on time and usage.
- **One talk at the start:** the beam's orch asks the operator all its questions, and the operator approves the goal.
  That approval turns auto on for this beam alone, and it goes off again when the goal is reached or a stop rule ends the work.
- **New features:** the `feature-note` row leaves a `feature` task to the operator with auto on too.
  In a goal project, the approved goal should count as that yes for work the goal needs.
- **Rounds:** the orch splits the goal into tasks, which run and land in the beam.
  When no task or open bug is left, the independent agent evaluates, and the orch makes the next round from its report.
- **The evaluating agent** starts cold each time, runs the checks, tries the result itself and names what is missing.
  For a game it must be able to start it, play and look at screenshots.
- **State:** the goal, the reports and the choices made stand on the board, since the orch's context is compacted several times on the way.
- **Stop:** the goal is reached, the limit is reached, or several rounds in a row gave no progress.
- **End:** the operator looks at the result and says yes before the beam lands on `main`.
- **Size:** the study puts the full version at about four to six tasks, the evaluating agent the largest.
  A first trial needs almost no code.

## Known

Claude Code has `/goal`, where a small model reads the conversation after each turn and says whether a condition is met.
It runs no command and reads no file, so it does not replace the evaluating agent.
Source: https://code.claude.com/docs/en/goal, read 2026-12-25.

## First trial

A small game in C# in a new sandbox hub, from one prompt and with a fixed limit.
Each time the operator has to step in is a fault to fix.
