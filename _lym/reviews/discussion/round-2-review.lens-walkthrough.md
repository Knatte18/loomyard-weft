```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision on one concrete case and checked the end state against what that decision is meant to achieve.

**Decisions walked**
- **D1:** worktree `loom.yaml` holding a flat `discussion_max_bounces: 3`. The cross-module pass writes `motif.discussion_max_bounces` (flat). `loom`'s turn then finds no discussion key. `motif`'s in-module move nests the key to `discussion.max_bounces` (`reviewbudget.SoftKey`). Purpose met.
- **D2 (apply):** `lym fabric reconcile` (SeedDefaults off) on a board dir with `tapestry.yaml` holding `plan.max_bounces: 2` and no `jacquard.yaml`. The pass creates `jacquard.yaml` (header plus the unit) and stubs `tapestry.yaml`. `jacquard`'s turn then finds the file present and takes the default branch, so the value loads. Purpose met.
- **D2 (dry run):** `lym config reconcile` with no `--apply`, on a hub worktree whose `loom.yaml` holds a `discussion:` block. The report is wrong (finding 1). Purpose not met.
- **D2 (scalar plus flat):** worktree `tapestry.yaml` holding scalar `plan: opus` and flat `plan_max_bounces: 2`. The pass writes `jacquard.plan` and `jacquard.plan_max_bounces` into a new file. `jacquard`'s table moves `plan` to `plan.model` first (the own-area entry sorts first, `move.go:62-72`), then nests the flat key. Purpose met.
- **D3 (hub):** hub `loom.yaml` holding only `discussion:`. The pass empties it (`MoveKeys` returns zero bytes, `move.go:121-122`), the pass writes the header-only base, and `loom`'s turn changes nothing. A second walk changes nothing. Purpose met.
- **D3 (standalone):** checkout with no board dir whose `loom.yaml` holds only `discussion:`. The header-only step is overwritten in the same call (finding 3). The intent of a present base is met; the stated end state is not.
- **D3 (restore):** walk fails after the pass. The worktree snapshot has `tapestry.yaml` through the config dir listing (`walk.go:585-600`) and `jacquard`/`motif` because they are registered (`walk.go:604-608`). D3 adds `tapestry.local.yaml` (it sits under ScratchDir, `layers.go:117-119`). The board path, `snapshotBoardConfig`, lists the whole config dir (`hubwide.go:261-277`). Purpose met.
- **D4:** `run_settings` `{tapestry: {implementer: weaver}, loom: {discussion: {max_bounces: 3}}}` carried by `carryMovedRunSettings`. The cross-module move runs in `MoveSettings` before each module's own table and leaves `loom: {}`, which `PrepareRunSettings` drops as empty (`runsettings.go:63-65`). For profiles, `moveBlocks` inside `ReconcileHubWideAt` (`configsync.go:556-595`) runs before `applyReinterpretations` (`walk.go:277`), so `ReinterpretJacquardBlocks` sees `motif`, not `loom.discussion`. Purpose met.
- **D5:** `loom.local.yaml` holding `discussion.max_bounces`. The load refuses it. `lym config reconcile --apply` runs the pass and the value lands in `motif.local.yaml` (all three are category None, `config.go:674-686`). Purpose met.
- **D6, D7:** prose and rename only; there is no mechanism to walk.

**Findings**

1. **MEDIUM · design · `_lym/discussion/decision-record.md#D2`.** On a dry run the module turns read the old, unmoved file, so the preview reports moved keys as pruned.
   - D2 places the pass "over a directory's files before any module's own move, seed or prune pass in that call". With `Apply` false the pass writes nothing.
   - Every module turn reads its file from disk: `os.ReadFile` in `reconcileSparseFile` (`internal/configsync/configsync.go:356`) and in `ReconcileHubWideAt` (`configsync.go:509`).
   - So `loom`'s turn under `lym config reconcile` (`PruneUnknown: true`, `internal/configcli/configcli.go:596`) or `--layer default`'s dry run (`internal/configcli/hubwide.go:200-207`) reports the `discussion:` block as Removed. `loom`'s table no longer names it (D1), and `motif`'s turn finds no file.
   - The preview tells the operator the values the apply would move are lost.
   - Fix: D2 states that the module turns of a call reconcile the pass's output bytes, not the on-disk file, so a dry run reports the move and not a prune.
2. **LOW · design · `_lym/discussion/decision-record.md#D2`.** "Expanded to the leaves the old file holds under it" does not say what a leaf is under a list value.
   - `loom.discussion` holds lists: `advisors`, a list of `{name, model}`, and the per-round `reviewer_model` and `reviewer_fan` (`internal/loomengine/template.yaml`, discussion block). `tapestry`'s OpenMaps are carried whole (`internal/loomengine/tapestry.go:140-144`).
   - `MoveKeys` addresses mapping keys only (`internal/yamlengine/move.go:76-88`), so an expansion that descends into a sequence has no path to move to.
   - Fix: D2 states that a list value, or a module's OpenMaps path, is one leaf, moved or dropped whole.
3. **LOW · consistency · `_lym/discussion/decision-record.md#D3`.** In a checkout with no board dir, D3's header-only `loom.yaml` is overwritten in the same call.
   - Standalone, `loom`'s turn runs `reconcileBaseWorktreeFile`, which fills the file from the template and writes it because Added is non-empty (`internal/configsync/configsync.go:324-343`).
   - The end state is a full `loom.yaml`, and it may carry `SparseBaseHeader`'s "hub's tuned values" comment.
   - Fix: D3 limits the header-only result to the hub base file and says a standalone worktree base is refilled by its own full reconcile.

**Tool calls**
- `sed`/`grep` over `internal/loomengine/tapestry.go`, `config.go`, `configreg.go` and the loom `template.yaml` discussion block: to see which moved paths hold lists or OpenMaps, which the manifest did not cover.

I created no throwaway repositories.
