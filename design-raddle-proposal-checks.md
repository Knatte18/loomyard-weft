# Mechanical checks on a raddle proposal before Raddle-File

`raddle-proposal-checks` · Task · enhancement, loom, board · running · Code-Burler-Review

## Seen (orch, 2026-12-06)

`raddle-stencil-tune` (4acf814cf) classified the faults of 55 raddle splits in `docs/research/raddle/raddle-stencil-tune.md`.
25 of them a mechanical check over the proposal would stop, run after Raddle-Write and before Raddle-File;
the report's "Mechanical checks" section lists each with the splits that show it.

## Decision (orch under full autonomy, 2026-12-06)

Add these checks over Raddle-Write's proposal, each refusing the proposal back to the writer with the fault named:

- A part with no `depends_on` edge to a run in flight, a released task or another split's draft that changes one of its packages.
- An edge to a task already landed.
- A cost line whose line count is not the sum of its package lines.
- A criterion or risk not carried as the record's whole bullet.
- A slug the board would refuse, checked before filing.
- A darn part past the size cut.
- A board merge of filed parts that leaves a decision id in no part's record, where the merge runs through lym.

The second review seat the same report describes is no part of this task.
