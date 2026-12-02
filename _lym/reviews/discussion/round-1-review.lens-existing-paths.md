```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the decision record. For each state the decisions change, I traced the code paths that already write, read or restore it.

**Paths traced, per decision**
- D2, `hubreconcile.walkHub`: hub-wide runs first, then `carryMovedRunSettings`, then the prime, then the pairs (`walk.go:145-183`). Survives: the hub files and `run_settings` move before any worktree.
- D2, `ReconcileHubWideAt` with `SeedDefaults` on (walk, `lym config reconcile --layer default`). **Breaks the Constraint's ordering claim.** The seed of an absent `jacquard.yaml`/`motif.yaml` happens inside that module's own turn (`configsync.go:515-530`). D2 puts the cross-module pass before every module's turn, so the files don't exist yet when the pass runs.
- D2, `ReconcileHubWideAt` with `SeedDefaults` off (`lym fabric reconcile` at `fabric.go:705`, clone at `clone.go:73`). **The record is silent here.** Nothing seeds the new hub file on these paths, yet D2 lists both as sites where the pass moves `tapestry.yaml` into `jacquard.yaml`.
- D2/D3, `ReconcileAll` from `lym config reconcile` (`configcli.go:596`), the walk (`walk.go:380`) and clone (`clone.go:122`). Survives if the pass runs at its head.
- D3, the walk's failure restore of the worktree config (`snapshotConfig`/`restoreConfig`, `walk.go:583-654`). **Breaks.** See F1.
- D3, the hub walk's restore. Survives: `snapshotConfig(boardDir)` reads every file in the board config dir, so the hub `tapestry.yaml` is restored.
- D3, removing the hub stub with `lym config reconcile --apply`. **Breaks.** With no `--layer`, `runReconcile` runs only `ReconcileAll` on the worktree and never touches the board dir (`configcli.go:590-596`). Only `--layer default` reaches `ReconcileHubWideAt` (`hubwide.go:185-231`).
- D4, `carryMovedRunSettings` → `configreg.MoveRunSettings` (`walk.go:450-471`). Survives once `MoveSettings` applies the cross table.
- D4, the profiles block move over the file and its template base (`configsync.go:556-595`, through `configreg.MoveSettings`). Survives: the base moves too.
- D4, `checkProfiles` → `PrepareRunSettings` (`runsettings.go:235-249`) and `LayerRunSettings` at seed. Survives if the in-memory move runs inside `PrepareRunSettings`.
- D4, `ReinterpretJacquardBlocks`. Survives: it is marker-gated once per hub, and D4 covers either order.
- D5, the load warning (`warnUnknownKeys`, `config.go:335-366`). **Breaks D5's text.** For the default layer the warning names `lym config reconcile --layer default --apply` from the prime, not `lym config reconcile --apply` (`config.go:342-343`).
- D6, readers of `tapestry` by literal name (`loomcli/wiring.go:471`, `fabriccli/merge_verbs.go:43`, `battencli/wire.go:860`, `shedrecipe/entries_gate.go:254`, `shedrecipe/entries_planwrite.go:106`, `LoadTapestryConfig` callers). D6's rename covers them.

**Findings**

F1. MEDIUM, class design, at D3 (`_lym/discussion/decision-record.md`, "The cross-module pass removes … a local `tapestry.local.yaml`").
- **Summary:** a walk that fails after the pass permanently loses the local `tapestry.local.yaml` values.
- **Mechanism:** the walk snapshots only files in the config dir plus the `ConfigFile`/`LocalFile` paths of registered modules (`internal/hubreconcile/walk.go:583-608`). Local files live under `ScratchDir`, not the config dir (`internal/configengine/layers.go:117-118`). Once `tapestry` is unregistered, its local file is never snapshotted. A failure after the write (`walk.go:386`, `walk.go:440`) then removes the new `jacquard.local.yaml`, since its prior is absent, and leaves `tapestry.local.yaml` deleted.
- **Fix:** the record states that the pass's removed and created files join the walk's snapshot and restore.

F2. MEDIUM, class consistency, at the Constraints bullet "The new modules' hub base files …" against D2.
- **Summary:** the Constraint says the walk's `SeedDefaults` seed creates `jacquard.yaml`/`motif.yaml` before the cross-module pass fills them. But the seed runs inside each module's turn of `ReconcileHubWideAt` (`internal/configsync/configsync.go:515-530`), and D2 runs the pass before every module's turn.
- **What else breaks:** `lym fabric reconcile` (`internal/fabriccli/fabric.go:705`) and clone (`internal/fabriccli/clone.go:73`) run without `SeedDefaults`, yet D2 names both as pass sites.
- **Fix:** the record says whether the pass itself creates an absent new hub file, sparse, on every site, or whether the seed is moved ahead of the pass.

F3. MEDIUM, class consistency, at D3 ("Only the operator's `lym config reconcile --apply` removes that stub") and D5 (default-layer warning and bound).
- **Summary:** plain `lym config reconcile --apply` never reaches the board dir. `runReconcile` with no layer calls only `ReconcileAll` on the worktree (`internal/configcli/configcli.go:590-596`); the hub files go through `reconcileDefaultLayer` under `--layer default` (`internal/configcli/hubwide.go:185-231`).
- **Same mismatch in D5:** today's default-layer warning names `lym config reconcile --layer default --apply` from the prime (`internal/configengine/config.go:342-343`). So D5's "the default and worktree layers warn … naming `lym config reconcile --apply`" misstates it.
- **Effect:** D3's stub remover and D5's bound name a command that neither removes the stub nor moves a default-layer value.
- **Fix:** name `lym config reconcile --layer default --apply` from the prime for the hub stub and the default layer.

Tool calls:
1. Read `snapshotConfig`/`restoreConfig` in `internal/hubreconcile/walk.go`: the restore path for files the pass removes was not in context.
2. Grepped the `tapestry` module-name readers and `touchesBoardSetting`: needed every reader of the renamed module.
3. Grepped the local-layer writers: looking for Seed-Child and other local-file writers.
4. Read the implementer lookups in `loomcli/wiring.go` and `fabriccli/merge_verbs.go`, plus `configengine.LocalFile`: to see how those settings are read and where local files live.

I created no throwaway repositories.
