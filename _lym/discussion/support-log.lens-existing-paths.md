```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: tracing the code that already runs over each state the record's decisions change.

**Findings**

1. **BLOCKING, D2 (and D5's way forward).** The values `loom.local.yaml` and `loom.yaml` hold under `discussion:` are pruned before `motif`'s cross-module move can reach them.
   - `configsync.ReconcileAll` walks `configreg.Modules()` in sorted order, so `jacquard`, then `loom`, then `motif`. For each module it reconciles the local file with prune forced on: `reconcileSparseFile(..., LayerLocal, opts.Apply, true)`. The file's doc says "A local file is pruned of every such key either way".
   - Under D1, `loom`'s template no longer has `discussion`. So `loom`'s pass prunes the whole `discussion:` block from `loom.local.yaml` before `motif`'s pass runs. D2 puts the move table on the owning module, so that pass comes too late.
   - Today's worktrees hold exactly this: discussion bounces in `loom.local.yaml`, per the stored-values research. Those values are lost on the first walk.
   - The same order breaks under `PruneUnknown` in two places:
     - `ReconcileAll` runs it for worktree files.
     - `ReconcileHubWideAt` runs it for the hub `loom.yaml` (`configcli/hubwide.go` passes `PruneUnknown: true`).
     So `lym config reconcile --apply`, the command D5 names as the way forward for a stray `discussion:` block, deletes that block instead of moving it.
   - `tapestry` is safe only because it is no longer registered and is never pruned.
   - D2 must state that every cross-module move in a reconcile runs before any module's prune or move-then-prune pass. Alternatively, the table can live on the old module, so that `loom`'s pass moves the block out before it prunes. The walk test in Acceptance criteria should assert the local `discussion` values survive. It names `loom.local.yaml`, but its outcome list does not say "values survive" for that file specifically.

2. **MEDIUM, D1 against D2.** D1 moves the flat `discussion_*` old names out of `loomMovedKeys` and into `motif`'s table. D2 then promises that `loom.discussion_max_bounces` reaches `motif.discussion.max_bounces` in one reconcile, through "old module's own table first".
   - Once the flat names leave `loom`'s table, `moveOldKeys` in `loom`'s pass no longer nests them.
   - The cross-module entry `loom.discussion → motif.discussion` matches a nested path, not the flat `discussion_max_bounces`.
   - `motif`'s own table runs only on `motif` files.
   - So the flat key stays in `loom.yaml` as an unknown key and is pruned under finding 1's order. The fix is to keep the flat names in `loom`'s table, or to have the cross-module table map each flat name too.

3. **MEDIUM, D4/D5: the run-start path.** `configreg.PrepareRunSettings` (`internal/configreg/runsettings.go`) turns an entry's `run_settings` into local-layer documents. It refuses an unregistered module with "module %q is not registered", and `internal/battencli/runsettings.go` calls it.
   - Only the walk calls `MoveRunSettings` (`walk.go`), and the walk runs only on a binary change.
   - An older build on another machine can write `tapestry.implementer` or `loom.discussion.*` into an entry after this machine's walk. Starting that task on the new build then fails, with no way forward naming `jacquard` or `motif`.
   - D5 covers the write path only, and D4 covers only what exists at walk time.
   - The record should say what the seed path does with an old name: move it in memory with the same table, or refuse it with the new name and a way forward. That is the same skew class D3 protects against for files.

4. **LOW, D4.** `runprofile.ReinterpretJacquardBlocks` builds the `jacquard` recipe block from the `tapestry` recipe block, using `jacquardSettings` to pick the modules. Today the `tapestry` recipe block holds `loom.discussion`, and that does not go into jacquard.
   - After the move the block holds a separate `motif` module.
   - "Now holding modules motif and jacquard" does not say whether `jacquardSettings` must leave `motif` out. A copy filtered only on `loom.discussion` would leak `motif` settings into the `jacquard` recipe block.
   - Its marker is already set on this hub, but it runs on a fresh hub's walk.

**Paths traced**

- **D1:** registry, `lym config --help` and `CheckSettingKey`. All survive.
- **D2:**
  - `ReconcileAll` local pass: **breaks** (finding 1).
  - `ReconcileAll` worktree pass under `PruneUnknown`: **breaks** (finding 1).
  - `ReconcileHubWideAt` in the walk, with `PruneUnknown` false: survives. `loom`'s `discussion` is kept as Preserved and then moved by `motif`'s pass.
  - `ReconcileHubWideAt` from the operator's reconcile, with `PruneUnknown` true: **breaks** (finding 1).
  - Flat old names: **break** (finding 2).
- **D3:**
  - The hub stub against the walk's `SeedDefaults` seeding: survives. `tapestry` is no longer a registered module, so nothing re-seeds the stub.
  - The new `motif` and `jacquard` hub files: the walk seeds them, since it passes `SeedDefaults: true` and seeds a per-worktree module when absent. Survives, so the new build's strict `Load` finds a present base.
  - An older build's strict load of the header-only stub: survives.
- **D4:**
  - `carryMovedRunSettings` in the walk: survives.
  - `PrepareRunSettings` at run seed: **breaks** for a value written after the walk (finding 3).
  - Profiles `moveBlocks`: survives.
  - `ReinterpretJacquardBlocks`: unclear (finding 4).
- **D5:**
  - Local-layer refusal at load: survives, since the walk precedes it through Ensure.
  - The way-forward command itself: **breaks** (finding 1).

**Tool calls**

1. Grepped `configsync.go` for its function and prune layout, to learn the order of moves and prunes across modules, which my context lacked.
2. Read the `ReconcileAll` loop and the hub-wide filter, to confirm the per-module sorted loop and the forced local prune.
3. Grepped `configengine/config.go` for absent-base handling and the `SeedDefaults` callers, to check whether the new modules' hub files get seeded.
4. Grepped for `run_settings` validation and `MoveRunSettings` callers, to find which paths read `run_settings` besides the walk.
5. Read the `PrepareRunSettings` doc and found its caller, to learn how the run-start path treats an unregistered module.
