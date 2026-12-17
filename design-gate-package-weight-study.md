# Find which test packages make the gates heavy, and how to cut them

`gate-package-weight-study` · Task · research, gate · starting · Worktree-Create

The operator finds the gates far too heavy, heavier than a while ago, and suspects `internal/fabricengine` has grown again after the cut that brought it down.
`gate.yaml` still exempts `internal/fabricengine` with a budget of 345 s against the default `package_budget_sec` of 60.
After the restructuring, the full `fabricengine` suite ran in under 20 s, down from about 2.5 min for weeks (operator, 2026-12-17).
`lym gate report --since 2026-12-17` lists the `fabriccli`, `gatecli` and `loomcli` exemptions as droppable, measured within 60 s by a whole-tree finalize call on Neve, but not `fabricengine`.
So `fabricengine` ran over 60 s in that call: find whether it has grown back, and since which change.

## What to find

- Each Go test package's test time per tier, from the tier run records this machine holds, now and at the time of the earlier `fabricengine` cut, so growth shows package by package.
- For the heaviest packages, `internal/fabricengine` first, the slowest top-level tests and what each spends its time on: process starts, git calls, tmux servers, sleeps or waits.
- Which tests could move to a later tier, share a fixture, or drop a wait, with the estimated saving of each.

## Caps and who runs it

- The writer reads existing tier run records and `lym gate report` output; that is the main input.
- Beyond that, at most 2 `lym gate test` calls, each naming one package, from the writer's pane in the task's worktree.
- No whole-tree call, no trial against a hub, and no model calls as part of the measurement.
- The writer keeps scratch files under the worktree's `.scratch/`, and keeps every other rule and shell guard.

## Report

A report under `docs/research/` with a table of the heaviest packages, their time now and before, the slowest tests in each, and a ranked list of cuts with estimated savings.
The run changes no code; each cut becomes a note of its own.
