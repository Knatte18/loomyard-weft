```yaml
lens: existing-paths
outcome: reported
```

**Lens: existing-paths.** I traced every existing code path that writes or reads what the record's decisions change.

**Paths traced, per decision:**

- **D2: walk, hub-wide pass.** `reconcileHubWide` builds its commit from `ChangedFilesRel` (walk.go:267-276). Survives, as long as the pass returns a `Result` for each file it touches.
- **D2: walk, worktree pass.** `reconcileWorktree` commits `ConfigFileRel(result.Module)` for each applied worktree-layer result (walk.go:388-399). Survives under the same condition. A removed path is staged as a deletion.
- **D2: clone, hub-wide.** `CloneAndWire` makes one whole-repo `b.Commit` (clone.go:73-89). Survives.
- **D2: clone, prime.** `ReconcileAll`, then `CommitAnchoredPaths` from results (clone.go:122-140). Survives.
- **D2: `lym fabric reconcile`.** `PullThenCommitWritten` from `ChangedFilesRel` (fabric.go:705-715). Survives.
- **D2: single-pair reconcile.** `reconcilePair` → `reconcileWorktree` (walk.go:196-208). Survives; it touches no hub file.
- **D2 / Constraints: SeedDefaults seed of an absent hub `jacquard` or `motif` file from the prime's copy.** In the walk, the hub-wide reconcile runs before the prime's own reconcile (walk.go:146-155). Breaks on a walk that seeds; see F3. The clone path survives because its prime `ReconcileAll` runs before `Ensure` (clone.go:122, 152).
- **D3: walk snapshot and restore.** The config dir is covered by `ReadDir`; registered local files are covered; `tapestry.local.yaml` is not (walk.go:583-623). D3 already names this. Survives once fixed as D3 says.
- **D3: `reconcileDefaultLayer`.** It snapshots and restores through `snapshotBoardConfig`, whose `ReadDir` covers the stub (hubwide.go:259-290). Survives.
- **D3: Bolt commit of a removed path.** `CommitWritten` stages the deletion (bolt.go:48). Survives.
- **D3 / D4: Seed-Child's local-layer rewrite.** `writeRunSettings` (seamchild.go:146-175) with `RemoveLocalOverrides` (wire.go:1671-1689). Breaks; see F1.
- **D4: `carryMovedRunSettings` → `MoveRunSettings`** (walk.go:450-473). Survives.
- **D4: run seed.** battencli `prepareRunSettings` → `PrepareRunSettings` / `LayerRunSettings` (battencli/runsettings.go:41-50). Survives with D4's in-memory move.
- **D4: board `run_settings` write.** `validateRunSettings` → `PrepareRunSettings` (boardcli/runsettings.go:217-235). Survives: it refuses, as D5 says.
- **D4: `lym config profiles` set.** It goes through `checkHubModule` → `CheckLoad`, not `setChecked` (hubwide.go:386-391). Breaks as D4 cites it; see F2.
- **D4: profiles block move and `profiles.template-base`.** `moveBlocks` → `configreg.MoveSettings` (configsync.go:561-597). Survives.
- **D4: `ReinterpretJacquardBlocks`.** It runs after `ReconcileHubWideAt` in the walk (walk.go:279). D4 covers both orders. Survives.
- **D4: dobbyengine's per-task lookup.** It reads only the beam block of `run_settings` (dobbyengine/tasksetting.go:250). Survives.
- **D5: `CheckSettingKey` and `SettingLookup`** (settinglookup.go:19-35). Survives; D5 states the new refusal.

**Findings**

**F1 — MEDIUM, design, `_lym/discussion/decision-record.md#D3`**
- **Summary:** Seed-Child removes stale local files only for registered modules. A `tapestry.local.yaml` that an older build's seed wrote outlives a later Seed-Child. The next reconcile's cross-module pass then moves its leaves into `jacquard.local.yaml` wherever the new seed left them unset. The run's local layer then no longer equals its run settings, which breaks the PATTERN-config-layers Local files rule that Seed-Child rewrites the local layer to equal them.
- **Evidence:**
  - `internal/battencli/wire.go:1671-1689`: `RemoveLocalOverrides` loops `configreg.Names()` only.
  - `internal/battenshed/seamchild.go:146-175`: the write and remove contract.
  - `internal/hubreconcile/walk.go:347-356`: the walk skips an incomplete pair, so its local files wait for a later pass.
- **Case:** an older build seeds a pair from `run_settings` `tapestry.implementer: weaver`. The operator later clears that key. The new build's Seed-Child writes no `jacquard` local file and leaves `tapestry.local.yaml` in place. The next single-pair reconcile moves `implementer: weaver` into `jacquard.local.yaml`.
- **Fix:** In D3, state that Seed-Child's removal of stale local overrides also removes the local file of every old module a cross-module table names (`tapestry.local.yaml`).

**F2 — LOW, consistency, `_lym/discussion/decision-record.md#D4`**
- **Summary:** D4 says a `lym config profiles` set is checked by `checkProfiles` through `setChecked`, and places the new refusal there. `profiles` is hub-wide, so its set is checked by `checkHubModule` → `module.CheckLoad`. `setChecked` serves only the worktree, local and machine layers. With D4's in-memory move inside `checkProfiles`, a refusal built where D4 points would never run on a profiles set.
- **Evidence:** `internal/configcli/hubwide.go:386-391`; `internal/configcli/configcli.go:258, 322, 341` (the `setChecked` callers).
- **Fix:** Name `checkHubModule` in `internal/configcli/hubwide.go` as the profiles write check that refuses an old cross-module name before `CheckLoad`.

**F3 — LOW, design, `_lym/decision-record.md#Constraints`**, bullet "The new modules' hub base files"
- **Summary:** The walk seeds an absent hub `jacquard.yaml` or `motif.yaml` from the prime's copy, and it does so before the prime's own reconcile renames the prime's `tapestry.yaml` and `loom.yaml` `discussion:` (walk.go:146-155). The prime has no `jacquard.yaml` or `motif.yaml` yet, so both hub files seed as header-only. Meanwhile `sparseSeed` prunes the `discussion:` block from a prime-seeded hub `loom.yaml` as an unknown unit. The prime's tuned values therefore never reach the hub default on that walk, as they did before. They stay only at the prime's worktree layer. The clone path survives because its prime `ReconcileAll` runs first.
- **Evidence:** `internal/configsync/configsync.go:520-528` and `410-431`; `internal/fabriccli/clone.go:122, 152`.
- **Fix:** In Constraints, state that the hub seed's prime copy also goes through the cross-module pass, or accept the loss and say so.

**Tool calls:**
1. grep for `LocalFile(` writers, plus `seamchild.go:140-200`: the Seed-Child local-layer write was not in the manifest.
2. `wire.go:1664-1700`: the `RemoveLocalOverrides` implementation.
3. grep for `setChecked` / `CheckLoad` callers and config-dir listers: which path checks a hub-wide profiles set.
4. `configcli.go:355-380` and `hubwide.go:370-400`: the hub-wide write check, `checkHubModule`.
5. `clone.go:120-175`: the clone's per-worktree commit list and its order against the walk.
6. `configsync.go:405-470`: `sparseSeed` and `primeConfig`, for the prime-seed path.

I created no throwaway repository.
