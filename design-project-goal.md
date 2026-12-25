# Work a project towards a goal, driven by its beam's orch

`project-goal` · Task · feature, orch, workspaces, board · draft

## Operator decision (2026-12-25)

This stays a draft until the operator says it starts.
No offer or empty queue releases it.

The operator settled these points of the design:

- The goal belongs to a project, which states it clearly.
- The orch of the project's beam drives the whole of it.
- An independent agent decides whether the goal is reached: it evaluates the result and writes a report.
  The report may stand on the board.

## Aim

The operator gives one prompt with a goal, such as a small game, and lym works for hours until it is reached, with no manual step on the way.
Today the orch asks the operator for the next task when a project runs dry.

## Proposed, for the Discussion to settle

- **The goal on the project:** what is to exist at the end, checks that can be run, and a limit on time and usage.
- **One talk at the start:** the beam's orch asks the operator all its questions, the operator approves the goal, and the beam then runs at `full`.
- **Rounds:** the orch splits the goal into tasks, which run and land in the beam.
  When none is left, the independent agent evaluates, and the orch makes the next round from its report.
- **The evaluating agent** starts cold each time, runs the checks, tries the result itself and names what is missing.
  For a game it must be able to start it, play and look at screenshots.
- **State:** the goal, the reports and the choices made stand on the board, since the orch's context is compacted several times on the way.
- **Stop:** the goal is reached, the limit is reached, or several rounds in a row gave no progress.
- **End:** the operator looks at the result and says yes before the beam lands on `main`.

## Known

Claude Code has `/goal`, where a small model reads the conversation after each turn and says whether a condition is met.
It runs no command and reads no file, so it does not replace the evaluating agent.
Source: https://code.claude.com/docs/en/goal, read 2026-12-25.

## First trial

A small game in C# in a new sandbox hub, from one prompt and with a fixed limit.
Each time the operator has to step in is a fault to fix.
