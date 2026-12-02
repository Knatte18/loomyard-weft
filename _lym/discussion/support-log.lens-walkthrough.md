```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case, using what the existing code hands each step.

**Findings**

1. **BLOCKING (D2, D5): the old module's reconcile prunes the moved block before `motif` gets to it.**
   - Case: a worktree's `loom.local.yaml` holds `discussion: {max_bounces: 2, hard_max_bounces: 3}`, which the record says most worktrees have.
   - `configsync.ReconcileAll` walks `configreg.Modules()`, which is sorted by name, and reconciles each module's local file with `pruneUnknown` hard-coded to `true`.
   - `loom` sorts before `motif`. In loom's turn, D1 has already dropped `discussion:` from loom's template, so `pruneSparse` removes the block and writes the file (or deletes it once it is empty).
   - By motif's turn there is nothing left to pull, and the values are lost on the first walk.
   - The same happens on any run with `PruneUnknown`. `configcli/hubwide.go` sets `PruneUnknown: true` for `lym config reconcile --apply`, so loom's turn prunes the block from the hub `loom.yaml` and worktree `loom.yaml` first. D5's "the next reconcile moves the value" is false when that next reconcile is the operator's.
   - D2's order ("old module's own table first, then cross-module, then new module's") is per key, but the loop runs per module and prunes the old file in the old module's own turn.
   - Fix: run the cross-module move before any module's prune in a reconcile, or have the old module's prune spare the paths another module's table names.

2. **MEDIUM (D4): `ReinterpretJacquardBlocks` would copy `motif` into a profile's jacquard block.**
   - `runprofile.jacquardSettings` builds the jacquard block by cloning the tapestry recipe block and removing only `loom.discussion`.
   - After the move, the tapestry block holds `motif: {discussion: …}`. Wherever the reinterpretation runs on a moved file (a fresh hub with no marker yet, or a walk that runs the block move first), the derived jacquard block keeps `motif.discussion`.
   - The record's claim that it "keeps deriving" with no change is wrong. It has to remove the `motif` module as well.

3. **LOW (D3): the stub rule contradicts itself, and the old files sit outside the loop.**
   - D3 says the stub is "never removed by a reconcile", then that `lym config reconcile --apply` removes it. The operator's command is a reconcile, so name it as the one exception.
   - No reconcile path touches a file of an unregistered module, because every loop goes over `Modules()`. Removing a worktree `tapestry.yaml`, a `tapestry.local.yaml` or the hub stub is therefore new handling run in jacquard's turn. That is fine as a plan detail, but the record never says which module's turn writes the other module's file.

4. **LOW (Constraints): the new modules' hub base files are never mentioned.**
   - It works today: the walk calls `ReconcileHubWideAt` with `SeedDefaults: true`, so an absent `jacquard.yaml` or `motif.yaml` in the board dir is seeded and then goes through `moveOldKeys`.
   - A strict load of `jacquard` before the walk would fail on the absent base. The record should state that the new modules' hub base files are seeded by the walk, as for any new per-worktree module.

**Walk per decision**

- **D1:** `loom.discussion.reviewer_fan` becomes `motif.discussion.reviewer_fan`. Met if D2 holds.
- **D2:** worktree `tapestry.yaml` holding `implementer: weaver`: met, since nothing prunes an unregistered module's file. `loom.local.yaml` holding `discussion` bounces: broken (finding 1).
- **D3:** hub `tapestry.yaml` with `plan.max_bounces: 2`: the walk seeds `jacquard.yaml`, the pull moves the value and the stub stays. An older build's strict load finds the header-only base. Met, with the wording issue in finding 3.
- **D4:** a `run_settings` entry with `tapestry.implementer`: met. The tapestry block of the `solid` profile is moved, but deriving its jacquard block is broken (finding 2).
- **D5:** an older build writes `discussion:` into the hub `loom.yaml` after the walk, then the operator runs `lym config reconcile --apply`. Broken: loom's turn prunes the value (finding 1). A `lym config tapestry` set naming `jacquard`: met.
- **D6:** renaming the setting references in the recipe yamls: met.
- **D7:** the new rule text is 276 characters, within the 280 cap: met.

**Tool calls**

- Grepped `configsync.go` for its functions and prune and move sites, to learn the reconcile order and where pruning happens. My context held only the subagent's summary.
- Read `ReconcileAll`, `reconcileSparseFile`, `pruneSparse` and the head of `ReconcileHubWideAt`, to check per-module ordering and that local files are always pruned. My context lacked the code.
- Grepped for `SeedDefaults` and read the seed branch, to check whether the walk seeds the new modules' absent hub files. My context lacked it.
- Read `runprofile.jacquardSettings`, to check how the jacquard block is derived after the move. My context had only the function's head.
- Read `yamlengine.MoveKeys`, to check how an old key that is also a mapping area (loom's `discussion`) is handled. My context lacked it. Result: it is left alone while it holds a mapping, so no finding.
