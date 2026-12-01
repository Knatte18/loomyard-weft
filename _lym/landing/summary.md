# Reconcile migrates stale and misplaced beam.yaml values safely

The hub config walk in `internal/hubreconcile` now handles three cases where a per-task `beam.yaml` value was left stale or misplaced.

## What changes

- **A value left in the hub's default `beam.yaml` fails no load.**
  The default file sets no per-task key, so the per-task lookup ignores such a value,
  but `dobbyengine.LoadConfig` still checked it, so a refused value there failed every load of the beam config
  that no worktree file overrode.
  `LoadConfig` now skips a per-task key whose winning layer is the default file.
  The walk's notice for a value kept there now names the prime's `beam.yaml` to move it to,
  and the line of a moved value names that file too.
- **A renamed value is rewritten in every worktree's own `beam.yaml`.**
  After `beam.autonomy`'s `unattended` was renamed to `full`, the hub-file rewrite ran once per hub
  and the local-file rewrite once per machine, so the tracked worktree file of the prime and of task worktrees kept `unattended`.
  The beam config then stopped loading there.
  `dobbyengine.RenameWorktreeValues` now rewrites every renamed per-task value,
  `beam.pull_request`'s `on` and `merge` included, in a worktree's own `beam.yaml`.
  `reconcileWorktree` runs it on every walk of every worktree and commits the file with that worktree's reconcile commit.
  The renamings sit in one list, `renamedValues`, which the board entries' run_settings rename reads too,
  so the next renamed value needs only a new entry there.
  The notice to the hub's orch names each file rewritten.
- **A moved key leaves the hub's default file only once the prime's upstream holds it.**
  The walk commits the move into the prime's `beam.yaml` and the drop from the default file in two detached pushes, in no set order.
  A machine that pulled the default file's commit first resolved the key from the template until its prime pulled the move.
  The default file now drops a key only once the prime's `beam.yaml` at the upstream tip of its records branch sets it.
  Until then the walk leaves the build stamp stale, and a later walk drops the key.
  A prime records branch with no upstream drops the key once the prime's own file sets it, as before.
  `fabricengine.(*Fabric).RecordsFileAtUpstream` reads that file at the upstream tip without a fetch,
  and `dobbyengine.MarkPublished` marks each setting whose key that file sets.

## Design decisions

- **The upstream check covers every key the default file drops, not only one this walk moved.**
  A later walk cannot tell a key it moved earlier from one the operator set in the prime,
  so a key the prime already sets also waits until the prime's upstream sets it.
- **A setting that waits is not mailed again.**
  Each verb that loads a reconciled config re-runs the walk while the stamp is stale,
  so only the walk that moves a setting reports it; later walks log the wait instead.
- **The worktree-file rename runs on every walk with no marker.**
  The file is tracked and committed per worktree, so the walk's own commit is what records the rename.
  A once-per-hub or once-per-machine marker is what let the worktree files fall through.

## Tests

- `TestLoadConfig` gains rows for a refused value the default layer alone holds, which loads,
  and one the worktree layer overrides with a refused value, which is still refused.
- `TestRenameWorktreeValues` pins the rewrite of each renamed value and the kept keys, an untouched file and an absent one.
- `TestMoveHubDefaultsToPrime` gains rows for a prime with an upstream: a moved key and a key the prime sets stay
  until the upstream sets them, and a key the upstream sets is dropped.
  It also checks that a moved or refused setting's line names the prime's file.
- `TestHubDefaultSettings_RefusesAFileThatDoesNotParse` gains a row for an unparseable file at the prime's upstream.
- `TestEnsure_RenamesRetiredBeamValuesInEveryWorktreesOwnFile` walks a hub whose prime and pair set renamed values in their own files.
- `TestEnsure_KeepsAMovedBeamSettingInTheBoardUntilThePrimesUpstreamHoldsIt` walks once before and once after a push of the prime's records branch.

## Merge danger

**Door:** one-way
**Blast radius:** reconcile
