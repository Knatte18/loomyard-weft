---
round: 1
focus:
  - "Stored cells at `@off`: trace every path that reads or writes `beam.autonomy_cells` (hub file, worktree `beam.yaml`, local file, the prime, a newly made hub or worktree) through `currentCellName`, `cellNamesCurrent`, `CellNamesCurrent` and `markCellNames`. Can a cell of the earlier level off be read as a cell of the new off, or a current `@off` cell be dropped or lost, in any order of reconcile, write, merge, restore or failed commit?"
  - "Stored old values: for each reader of an autonomy level or cell name (beam config, run profiles, a board entry's `run_settings`, verb inputs, the status bar click, records and events, the away and unattended carries), does `halts` or `full` still give the same mode as before, before and after the reconcile rewrites it? Include a hub or machine not reconciled for a while, or still on an older build."
  - "The reinterpretation chain in `internal/dobbyengine/autonomyfold.go` and `internal/hubreconcile`: check what a hub gets when the two-levels and the off/on reinterpretations run together or only one has run already, now that the two-levels step no longer rewrites the hub file. Does a deploy ever change the mode of a hub, or lose or double a notice line or a fold?"
  - "`lym config` set and unset of a cell: check `admitCellWrite` and `hubgeom.ReconcileCellNames` for what they write and commit before the requested write, what happens when the reconcile refuses or partly fails, and whether every other writer of a cell is covered."
  - "`on` and `off` as YAML scalars: is every writer and reader of these values covered (templates, hub file rewrite, `yamlengine` sets, board entries, profiles), so that lym's own reader takes them as text, and do the tests asked for by the record check that?"
  - "Rename completeness: search code, help texts, messages, stencils, orch role files, PATTERN entries, docs, glossaries and test names for `halts`, `full`, `full autonomy` and `auto full` left in the autonomy sense, and for plain words the script changed that meant something else."
  - "Wording against the operator decision: is \"full auto\" used only where the operator is also away, and do the glossaries (full and core) list the retired names as words not to use?"
  - "Commit messages and departures: compare the three commits and their claims, including the re-recorded tmux session testdata, with the diff. The record asks the change description to say how a stored `@off` cell is told apart from a new one."
---

Seed for round 1. The diff is mostly a mechanical rename.
The behaviour that can go wrong sits in the compatibility reads, the reconcile rewrite and the marker that tells the two meanings of `off` apart.
