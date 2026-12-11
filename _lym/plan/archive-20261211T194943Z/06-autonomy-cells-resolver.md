# Card 6 — autonomy-cells-resolver

**Create:**
- `plan:internal/dobbyengine#AutonomyCells` -> `type AutonomyCells struct`
- `plan:internal/dobbyengine#LookupAutonomyCells` -> `func LookupAutonomyCells(chain TaskSettingChain) AutonomyCells`
- `plan:internal/dobbyengine#AutonomyCells.Reading` -> `func (c AutonomyCells) Reading(level AutonomyLevel, read bool) stopclass.Reading`
- `plan:internal/dobbyengine#TestLookupAutonomyCells` -> `func TestLookupAutonomyCells(t *testing.T)`

**Edit:**
- `internal/dobbyengine#TaskSettingChain`
- `internal/dobbyengine/doc.go`
- `internal/hubgeom#parentOfChain`
- `internal/dobbyengine#placeSpec`
- `internal/dobbyengine#buildChain`

**Uses:**
- `internal/dobbyengine#TaskSettingPlace`
- `internal/dobbyengine#AccountBeamAbsentError`
- `internal/dobbyengine#writeBeamLocalLayer`
- `internal/hubgeom#TaskSettingChainFromBoard`
- `plan:internal/dobbyengine#checkAutonomyCell`
- `plan:internal/beamsetting#AutonomyCellsKey`
- `plan:internal/stopclass#Reading`
- `plan:internal/stopclass#Override`
- `plan:internal/stopclass#RefusedOverride`
- `plan:internal/stopclass#UnreadPlace`

**Intent:**
Resolve `beam.autonomy_cells` per cell, at call time, nearest place first, over the per-task chain (D8), in a new file `internal/dobbyengine/autonomycells.go` beside `LookupAutonomy`.

Which places.
A beam's place is a place that is neither a board entry's nor the chain's last, the prime's, as `isBeamMergeTask` already reads a chain: `TaskSettingChainFromBoard` builds each beam that way, open or done, present or marked `Absent`, and `parentOfChain` builds each parent after its head that way.
`LookupAutonomyCells` walks the chain nearest first and reads:
- each beam's place whose worktree is on this machine: the tracked file `configengine.ConfigFile(Anchor, beamsetting.Module)` alone, never its local file;
- the chain's last place, the prime's: the Bolt file `configengine.ConfigFile(Board, beamsetting.Module)`, or the prime's tracked worktree file when the place has no Board.
It reads nothing of a board entry's place, a ParentOf walk's head included: not its worktree's files and not its `run_settings` (D8).
A beam's place marked `Absent` is an unread place, named `the beam "<slug>"`, with the way forward `make the worktree of "<slug>" on this machine`, as `AccountBeamAbsentError` words it.
`parentOfChain` leaves a parent whose worktree is not on this machine out of the places, as today, so the account and per-task lookups keep their answers;
it records the parent's slug in a new `TaskSettingChain.AbsentParents []string` field, which only `LookupAutonomyCells` reads, as an unread place worded as an absent beam.
A file that does not exist sets nothing.
A file that does not read or parse, or whose `autonomy_cells` is no map, is an unread place named by its path, its way forward "fix <path>: <the read error>".

What it answers.
`AutonomyCells` holds `Overrides map[stopclass.Cell]stopclass.Override`, `Refused []stopclass.RefusedOverride` and `Unread []stopclass.UnreadPlace`.
Each entry passes through `checkAutonomyCell` with its file's path as where, and `hubFile` set for the prime's Bolt file, so a refused entry's way forward names the write that lands in its own file; the first place that sets a cell with an accepted verdict decides it, its source that path.
A refused entry reads as unset, so a place farther up may still set the cell, and is kept in `Refused` with the refusal's text as its way forward.
`AutonomyCells.Reading` returns `stopclass.Reading{Level: level, Read: read, Overrides, Refused, Unread}`.
The lookup logs nothing itself; card 7's reader warns.
`dobbyengine/doc.go` adds the lookup to its list of the per-task lookups.

Test (D8 acceptance, tier0, beside `tasksetting_test.go`).
`placeSpec` gains `board bool`, which gives the place a Bolt directory of its own in the temp tree, holding `file` as its beam.yaml, and `buildChain` sets that directory as the place's `Board`; no existing row sets it.
`TestLookupAutonomyCells` builds chains with `buildChain` and `writeBeamLocalLayer`:
- a task entry place whose worktree file sets `accept-held@full: held` and whose `run_settings` hold a beam `autonomy_cells` entry, then a beam place whose tracked file sets `queue-move@halts: operator` and `scope-note@full: operator` and whose local file sets `cancel@full: operator`, then the prime place with `board` set whose Bolt file sets `queue-move@halts: orch`, `resume@off: orch` and `accept-held@halts: held`.
  It wants `queue-move@halts` operator from the beam's file, `scope-note@full` from the beam's file and `resume@off` from the Bolt file, each with its source path;
  no `accept-held@full` and no `cancel@full`, since the task's file, its `run_settings` and the beam's local file are never read;
  and `accept-held@halts` in `Refused` with a way forward naming `operator`, `orch` and `--layer default`.
- a chain with an absent beam place, `AbsentParents` holding one slug, and a prime whose Bolt file does not parse wants all three in `Unread`, the absent beam and parent named by their slugs and the Bolt file by its path.
- `configengine.ValidateLocal(ConfigSpec(), …)` over a document holding `autonomy_cells` is refused, the rule that refuses the key in a local layer and in a `run_settings` block.
The new tier0 test adds under 0.2 seconds to one tier0 run.

**ImpactSummary:** one new lookup in dobbyengine with no production caller until card 7, one chain field that only it reads and that the ParentOf walk fills, and one test-helper field; no existing lookup's answer changes.
