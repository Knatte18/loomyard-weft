```yaml
lens: code-correctness
outcome: reported
```

Task: run each function, branch and error path the diff changes with a concrete case, and report wrong results. I checked everything by reading. Nothing was built or run.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `stopclass.RenamedLevel`, `ReadStampedLevel` | `halts`, `full`, `true`, `unattended`, `""` | correct |
| `checkTaskSetting` (autonomy) | `halts`, `false`, nil, `unattended` | correct |
| `cellNamesCurrent` | marker absent, marker present | correct |
| `currentCellName` | no `@`; `@off` in an unmarked file; `@halts` beside `@off` in a marked file | correct |
| `currentCellName` as read by `readFile` | `@full` beside `@on` in an unmarked file | wrong, finding 3 |
| `planCellFold` | empty map; old `@off` beside `@halts` (unset, then set again); folded rows; a verdict the cell no longer takes; an unknown verdict | correct |
| `applyCellFold` | one name in both `unset` and `set` | correct |
| `foldWorktreeCells` | no map; marked file | correct |
| `ReinterpretAutonomyOffOn` | empty file; no cells; null cells | correct |
| `ReinterpretAutonomyTwoLevels` and its profile form | `off`; no level set | correct, bytes unchanged |
| `RenameWorktreeValues` | board unmarked; `Unset` succeeds and `Set` fails (the caller restores the snapshot) | correct |
| `CarryAutonomyLevels`, `rewriteLocalAutonomy` | prime holding `full`; prime holding a boolean; `Set` fails | correct |
| `renamePrimeBeamValues` with the fold | board unmarked; board marked; held account number | correct |
| `markCellNames` | prime; unmarked board; already marked | correct |
| `reconcileWorktree` | commit fails with no other writer | correct, file and marker both restored |
| `reconcileWorktree` | commit fails after another process wrote `beam.yaml`; process killed before the marker is written | wrong, finding 4 |
| `MarkReinterpretationsOnFirstWrite` with an old prime file | fresh board, prime holds an old `@off` | correct |
| `admitCellWrite` | unrelated key; task strand on the worktree layer | correct |
| `admitCellWrite` | default layer from a task worktree; unset of an old name | wrong, findings 2 and 5 |
| `ReconcileCellNames` | no hub; board marked and pair not; reconcile skipped | correct |
| Editor path to a cell | new `@off` entry in an unmarked file | wrong, finding 1 |
| `autonomyLevelNamed` | `full`, unknown name | correct |
| `ReadState`, `stripStamp` | `halts`, unknown stamp | correct |

**Findings**

1. **MEDIUM, `design`, `internal/configcli/configcli.go:127` (`editOne`): a cell written in the editor skips the carry, so a new `@off` entry is ignored and later deleted.**
   - Only `--set` and `--unset` call `admitCellWrite`. `lym config beam` in an editor and the menu do not.
   - Case: after a deploy and before any reconcile, the operator saves `queue-move@off: operator` in an unmarked `beam.yaml`.
   - `CheckAutonomyCells` skips the entry as gone, so the save reports success. `LookupAutonomyCells` skips it too, so the orch still takes the step. The next reconcile then removes the entry as "of an earlier level off that is gone".
   - The operator's guard is lost with no refusal; the only trace is the later notice.
   - Fix: carry the cells before opening the editor on `beam`, for the default and worktree layers.
   - Evidence: `internal/configcli/configcli.go:127-196`, `internal/configcli/hubwide.go:592-636`, `internal/dobbyengine/autonomycells.go:108` and `:296`, `internal/dobbyengine/autonomyfold.go:59-73`.

2. **LOW, `design`, `internal/configcli/hubwide.go:121` (`admitCellWrite`): unsetting a cell by its earlier name carries the file and then fails.**
   - Case: an unmarked file holds `cancel@full: foo`. The refusal's way forward names `--unset beam.autonomy_cells.cancel@full`.
   - That command first folds the entry to `cancel@on: foo`. `Unset` then fails with "no key autonomy_cells.cancel@full in the file", and the entry stays under its new name.
   - `--unset autonomy_cells.queue-move@halts` on a valid entry fails the same way and leaves the override in force.
   - Fix: map the requested keys to the current names after the carry.
   - Evidence: `internal/configcli/hubwide.go:128`, `internal/dobbyengine/autonomycells.go` (`autonomyCellCommands`), `internal/configengine/set.go` (`Unset`), `internal/yamlengine/layers.go` (`RemoveKeys`).

3. **LOW, `design`, `internal/dobbyengine/autonomycells.go:121` (`readFile`): in an unmarked file, an earlier name beats the current name set beside it, and the reconcile then changes the answer.**
   - Case: an unmarked file holds `cancel@full: orch` and `cancel@on: operator`. Entries are read in name order and the first one decides, so the cell reads `orch`.
   - `planCellFold` keeps the stricter verdict, so after the reconcile the cell reads `operator`.
   - The doc at line 49 says the earlier name counts "unless the current name is set beside it", which holds only in a marked file.
   - The editor path in finding 1 can produce such a file.
   - Fix: have the reader take the stricter verdict too, or the current name.
   - Evidence: `internal/dobbyengine/autonomycells.go:49`, `:108`, `:121`; `internal/dobbyengine/autonomyfold.go:73` and the default branch of `planCellFold`.

4. **LOW, `design`, `internal/hubreconcile/walk.go:491` (`reconcileWorktree`): the carried cells and their marker can come apart, and the next walk then deletes live `@off` cells.**
   - Case A: the walk rewrites `queue-move@halts: operator` to `@off` and writes the marker. Another process then writes `beam.yaml`, and the commit fails.
   - `ownWrites` leaves `beam.yaml` out of the restore because its bytes changed, but it still removes the marker. The file now holds a current `@off` entry with no marker.
   - Case B: the process is killed between `RenameWorktreeValues` and `markCellNames`, which leaves the same state.
   - In both cases the next walk drops the entry as one of the earlier level.
   - Fix for case A: keep the marker when `beam.yaml` is left out of the restore.
   - Evidence: `internal/hubreconcile/walk.go:491-519`, the restore calls after `f.Commit`, and `ownWrites`; `internal/dobbyengine/autonomyfold.go:59-73`.

5. **LOW, `design`, `internal/configcli/hubwide.go:121` (`admitCellWrite`): a default-layer cell write that will be refused reconciles and commits first.**
   - Case: `lym config beam --layer default --set autonomy_cells.queue-move@off=operator` from a task worktree on an unmarked hub.
   - `refuseTaskStrandCellWrite` returns nil for any layer but the worktree's. `ReconcileCellNames` then walks and commits the hub, and only afterwards does `setModule` call `refuseHubWrite` and refuse.
   - The doc comment says "A write the calling session may not make is refused first", which is false for this layer.
   - Fix: run the hub write guard before the carry, or correct the comment.
   - Evidence: `internal/configcli/hubwide.go:119-128`; `internal/configcli/configcli.go`, `dispatch` and the `LayerDefault` case of `setModule`.

**Tool calls**

1. `internal/dobbyengine/autonomyfold.go` 240-372 and `reinterpret.go` 385-470 and 590-740: my context held only a summary of these bodies.
2. `setChecked`, `setHubWide`, `editHubWide` and `autonomyLevelNamed`: one hop past the dispatch code I had.
3. `configengine.Set` and `Unset`, `header.html`, and line numbers for evidence: the fold calls the first two, and I had neither body.

I created no throwaway repository.
