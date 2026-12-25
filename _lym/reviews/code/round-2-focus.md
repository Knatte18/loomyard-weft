---
round: 2
focus:
  - "Every path that writes or removes a `beam.autonomy_cells` entry: `--set` and `--unset` in `dispatch` (internal/configcli/configcli.go), the editor save in `editOne`, `lym config menu` and the staged hub copy in `copyStagedToHub` (internal/configcli/hubwide.go). For each, on a beam.yaml with no marker and on a marked one, does what the command reports match what the readers count and what the next reconcile keeps, for `@off`, `@halts` and `@full` names? Where a save is refused, can a beam.yaml the reconcile cannot parse still be opened and repaired?"
  - "The marker's lifecycle in internal/hubreconcile/walk.go (`markCellNames`, `ownWrites` and the restores after a failed step): can the marker be removed while a current `@off` cell stays in beam.yaml, including when another process wrote the file meanwhile? Is a marker that is kept ever committed?"
  - "Agreement between the lookup (internal/dobbyengine/autonomycells.go), the write check and the reconcile fold (`planCellFold`) on an uncarried file that holds one cell under two names: does the verdict stay the same across the reconcile, and does a nearer file still win over a farther one?"
  - "`admitCellWrite` (internal/configcli/hubwide.go): can a command that is then refused still reconcile or commit a config first?"
---

The entries follow the places where the marker decides whether a cell counts.
