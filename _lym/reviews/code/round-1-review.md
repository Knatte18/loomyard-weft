---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/configcli/configcli.go:173
    summary: "An `@off` cell saved through the config editor or `lym config menu` into a beam.yaml with no marker is reported as saved, but no reader counts it and the next reconcile deletes it as a cell of the earlier level off."
    fix: "Refuse the save instead of reconciling before the editor opens: the editor is also the way to repair a beam.yaml the reconcile cannot parse, so it must open when a reconcile fails. Add an exported function to `internal/hubgeom` (configcli already imports it, and it already imports `hubreconcile`, `stopclass` and `dobbyengine`; configcli's non-test files import none of those three). It takes the config's base dir and the file's bytes before and after the save, and returns the `beam.autonomy_cells` names ending in `@off` that the save adds or gives another verdict, or none when `hubreconcile.CellNamesCurrent(dir)` is true. Call it for the beam module when `dirs.board` is not empty, in two places. In `editOne`, beside the `refuseMovedAwayEdit` check at configcli.go:173, with `dirs.worktree`, and refuse through the same `rollBack(path, snap, ...)`. In `copyStagedToHub`, beside the `refuseMovedAwayEdit` check at hubwide.go:659, with `dirs.board`, wrapping `errHubFileLoad` so the staging copy is kept. The message names each cell and the way forward `lym config beam --set autonomy_cells.<name>=<verdict>`, with `--layer default` for the hub file, which carries the file first. Update the paragraph at `internal/configcli/doc.go:68`, which names only `--set` and `--unset`. Add the case, a new `@off` entry saved in an unmarked worktree file, as a row or assertion in the existing editor tests of configcli; which fixture there has a board and a marker-free worktree is unverified."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/configcli/configcli.go:557
    summary: "`lym config beam --unset autonomy_cells.<action>@halts` or `@full` on a file not carried yet first renames the entry and then fails with \"no key\", so the override stays in force under its new name."
    fix: "In the `--unset` branch of `dispatch`, after `admitCellWrite` returns, replace each `autonomy_cells.<action>@halts` or `@full` key that the layer's file no longer holds with the same key at its current level name, and pass the replaced keys to `unsetKeys`. Keep a key the file still holds as it is, since a marked file can hold an earlier name an older build wrote. `dirs.layerFile` gives the file and `stopclass.RenamedLevel` the current name; configcli's non-test files do not import `stopclass` today, and whether an enforcement test forbids that import is unverified, so put the mapping in `internal/hubgeom` if one does. When the carry dropped the entry altogether, the \"no key\" refusal may stand."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/autonomycells.go:121
    summary: "In a beam.yaml not carried yet that holds a cell under both names, such as `cancel@full: orch` beside `cancel@on: operator`, the lookup takes the first in name order while the reconcile keeps the stricter, so the cell's verdict changes at the reconcile."
    fix: "In `readFile`, collect the file's accepted verdicts per cell first, joining two entries of one cell with `stricterVerdict` (same package, `autonomyfold.go`), and then copy each cell not already in `c.Overrides` from that per-file map. The nearest place must still win over a farther one, so the join stays inside one file. A marked file is unaffected, since `currentCellName` reports its earlier-named duplicate as gone. Correct the sentence in the `LookupAutonomyCells` doc comment that says an earlier name reads \"unless the current name is set beside it\": that holds only in a carried file, and in another the stricter verdict wins. Add the pair to the uncarried beam file in `ReadsBeamAndBoltFilesNearestFirst` in `autonomycells_test.go`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/walk.go:543
    summary: "When a worktree's reconcile commit fails after another process wrote beam.yaml, the restore keeps that process's file but removes the marker, so a current `@off` cell in it is ignored and deleted by the next walk."
    fix: "At the three restores that follow `markCellNames` (walk.go:517, 537 and 543), drop the marker's path from the map `ownWrites` returns when beam.yaml was changed by another process, so the marker stays. Test that by the file's bytes: beam.yaml is not in the returned map and its bytes on disk differ from `prior[beamFile]`. Do not test `written` alone, since `written` lacks beam.yaml when the walk changed nothing in it, and a `lym config --set` admitted while the marker stood can have written an `@off` cell there. A small function around `ownWrites` used at the three sites is enough. The kept marker is then uncommitted, and `markCellNames` returns no path for a marker that exists, so a later walk does not commit it; whether the other process's own records sync takes it in is unverified, and if it does not, have the walk add an uncommitted marker to its files. Extend the restore test in `snapshot_test.go` with a beam.yaml another process wrote after the marker."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/configcli/hubwide.go:128
    summary: "A default-layer cell write from a task worktree or a task session reconciles and commits the hub's config before the hub write guard refuses the write, against the doc comment that says such a write is refused first."
    fix: "In `admitCellWrite`, before `hubgeom.ReconcileCellNames`, look up the module and resolve its layer with `dirs.layerFile`, returning its error. For `configengine.LayerDefault` and `configengine.LayerMachine`, call `dirs.hubWriteGuard(module)` when it is not nil, and return its error, or its refusal text as an error. Call the guard itself and not `refuseHubWrite`, which writes to the command's output. `setModule` asks the guard again later, which is harmless: the guard only reads."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/configengine/config.go:114
    summary: "The comment on `reinterpretedMarkerPrefix` still calls the file a board marker, though the change also puts one beside a worktree's beam.yaml."
    fix: "Change \"the name of a board marker\" to \"the name of a marker\" in that comment."
---

# Review: Name the autonomy levels off and on, round 1

The rename is complete in code, config, help, stencils, PATTERN entries, docs and both glossaries.
Stored `halts` and `full` read as `off` and `on` in every reader I traced, before and after the reconcile.
The marker keeps an old `@off` cell dead in the reconcile, the lookup and the write check.
The findings are edges around that marker: ways to write or remove a cell that go past it, and one failure path that removes it.

This is a review by reading.
Nothing was built and no test was run in this round.

### [MEDIUM] An editor save of an `@off` cell in an unmarked file is lost

**Location:** `internal/configcli/configcli.go:173` (`editOne`) and `internal/configcli/hubwide.go:659` (`copyStagedToHub`)

**Issue:** Only `--set` and `--unset` go through `admitCellWrite`; `dispatch` sends an editor run straight to `editOne`, and `menu` does the same.
After a deploy and before the first reconcile, an operator saves `queue-move@off: operator` in the editor.
The command reports success.
`CheckAutonomyCells` and `readFile` both skip the entry as gone, so the orch goes on taking the step the operator meant to keep.
The next walk deletes the entry with the line "goes, since it is of an earlier level off that is gone", which is false for this one.
The change description states this behaviour, but nothing tells the operator at the save.
The code-affected-set lens found the same defect.
Both lenses offered a reconcile before the editor opens; the fix refuses the save instead, since a broken `beam.yaml` must stay repairable in the editor.

### [LOW] Unsetting a cell by its earlier name renames it and then fails

**Location:** `internal/configcli/configcli.go:557` (`dispatch`)

**Issue:** `admitCellWrite` carries the file, which moves `queue-move@halts` to `queue-move@off`.
`Unset` then looks for `autonomy_cells.queue-move@halts`, and `RemoveKeys` answers that the file holds no such key.
The override the operator asked to remove stays in force.
The refusal text of `checkAutonomyCell` prints the entry's name as the file writes it, so lym's own way forward can name such a command.

### [LOW] Two names of one cell in an uncarried file read differently before and after the reconcile

**Location:** `internal/dobbyengine/autonomycells.go:121` (`readFile`)

**Issue:** `currentCellName` reports an earlier name as gone beside its current name only when the file is marked.
In an unmarked file both entries reach the same cell, and the first in name order decides: `cancel@full` before `cancel@on`.
`planCellFold` joins the two with `stricterVerdict`.
A cell at `orch` before the reconcile can therefore be at `operator` after it.
An older build refuses `@on`, so such a file comes from a hand or editor edit made with this build.

### [LOW] A failed commit can remove the marker from under a current cell

**Location:** `internal/hubreconcile/walk.go:543` (`reconcileWorktree`)

**Issue:** The walk writes the marker and then commits, which can take long.
Another process may write `beam.yaml` meanwhile, and a `lym config --set` of a cell is admitted then, since the marker stands.
If the commit fails, `ownWrites` leaves that `beam.yaml` in place but still lists the marker, whose bytes nobody changed, and the restore removes it.
The `@off` cell then stands in an unmarked file, and the next walk drops it.

### [LOW] A refused default-layer cell write reconciles the hub first

**Location:** `internal/configcli/hubwide.go:128` (`admitCellWrite`)

**Issue:** `refuseTaskStrandCellWrite` returns nil for every layer but the worktree's.
`lym config beam --layer default --set autonomy_cells.queue-move@off=operator` from a task worktree of an unmarked hub therefore walks and commits the hub's config.
Only afterwards does `setModule` ask the hub write guard, which refuses.
The doc comment says "A write the calling session may not make is refused first."

### [NIT] The marker prefix's comment names only the board

**Location:** `internal/configengine/config.go:114`

**Issue:** The comment says the prefix opens "the name of a board marker".
The next doc comment in the file says a worktree's anchor can hold one too.

## Rejected

- Machines on an older build act as at auto off once the hub's file says `on` (lens code-scope, LOW): a shipped build cannot be changed, the goal itself asks the reconcile to rewrite the value, and the change description covers mixed versions.
- A process killed between the cells' rewrite and the marker leaves the state of F4 (part of a code-correctness finding): the window is the moment between two file writes in one walk, and writing the marker first would let an old `@off` cell come to life, which the goal forbids.
- A merge could bring a parent's marker to a worktree whose cells are not carried (an open question from lens code-affected-set): `internal/fabricengine/merge.go` states that "the weft is not a merge participant", so no lym merge moves these files.
- `.claude/skills/board-policy/SKILL.md` still explains the levels as `halts` and `full` (noted by lens code-affected-set): the file is untracked and git-excluded, so it is not part of this target.
