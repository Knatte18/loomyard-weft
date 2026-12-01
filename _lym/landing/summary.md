# Config reconcile migrates stale beam values and drops moved keys late

A value left in the hub's default `beam.yaml` no longer fails a config load, and a renamed per-task value in a worktree's own `beam.yaml` is rewritten by that worktree's reconcile.
The walk that moves per-task beam keys off the board also drops a key only once the prime's upstream holds it.

Closes #317

## What changes

- **A default-file value fails no load.**
  A per-task beam key takes no value from the hub's default `beam.yaml`.
  `dobbyengine.LoadConfig` now skips the per-task check for a value whose origin is the default layer, so such a value is ignored instead of failing the load.
  Reconcile's notice still reports it, and now names the prime's `beam.yaml` as the file to move it to.
- **Renamed values are rewritten in every worktree.**
  A rename such as `beam.autonomy: unattended` to `full` was applied only to the hub file and, once per machine, to local files.
  The worktree layer is tracked with each worktree's records, so a marker passed over it and the stale value kept failing loads.
  `dobbyengine.RenameWorktreeValues` rewrites each renamed per-task value in the worktree file, and `hubreconcile.reconcileWorktree` commits it on every walk.
  The run settings and the worktree files rename from one list, `renamedValues`, so they cannot drift apart.
  The hub-file reinterpretations keep reading their own tables.
  The reconcile mail now lists the rewritten values.
  The retired-value flag for a worktree-layer file says the walk rewrites it and gives no way forward;
  a value in a local file still gets the way forward.
- **A moved key leaves the board only once the prime's upstream holds it.**
  The walk used to commit the prime and drop the keys from the board in two pushes with no set order.
  A machine that pulled the board before the prime resolved every moved key from the template.
  `fabricengine.Fabric.RecordsFileAtUpstream` reads a file at the upstream tip of the records branch, without fetching.
  `dobbyengine.MarkPublished` marks each setting as published when that file sets its key, and only published settings are dropped.
  With no upstream, a key the prime's own file sets, or that the move writes there, counts as published.
  A key that waits stays in the board's file and keeps the build stamp stale, so a later walk drops it.

## Design decisions

- A waiting key whose prime already sets it gets no notice line, and a refused value's line is held back while any key waits.
  Otherwise every walk until the key leaves would mail the same line again.
- The moved-key mail, the walk's skip log and the `dobbyengine` and `hubreconcile` package docs describe the waiting state.
  `pattern/PATTERN-config-layers.md` is updated to match.
- The worktree rename is no `configreg.Reinterpretation`.
  A reinterpretation runs once per hub behind a marker, which is how the first rename missed these worktrees.

## To check

- Check that the flag text for a renamed value in a worktree file (`internal/dobbyengine/reinterpret.go`) agrees with the rewrite the walk now does.
  The flags and the package docs name both a flag and a rewrite.
- Check by hand, across two machines, that a waiting key the prime already sets stays out of the notice,
  and leaves the board's file on the first walk after the prime's push reaches its upstream.
  The integration tests in `internal/hubreconcile/ensure_integration_test.go` cover the walk on one machine.

## Merge danger

**Door:** one-way
**Blast radius:** beam
