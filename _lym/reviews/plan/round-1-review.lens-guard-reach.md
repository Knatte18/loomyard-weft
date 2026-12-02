```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: whether each guard, refusal and branch the cards add can be reached from a real entry point.

**Per guard, reachable or not**

- **Card 2, `Set` refusing a `MovedAway` name** (`lym config loom --set discussion.<key>=…`, flat `discussion_*`): reachable. The path is `runConfig` → `dispatch` → `setChecked` or `setHubWide` → `configengine.Set`, and the refusal comes before any write.
- **Card 2, `ValidateLocal` refusing a `MovedAway` local unit**: reachable.
  - A `loom.local.yaml` holding `discussion:` reaches it on load and on a local editor save.
  - `refuseMovedKey` lets it pass first, because Card 4 drops the `discussion` and flat `discussion_*` entries from `loomMovedKeys`.
  - `PrepareRunSettings` → `checkLocalDocument` reaches it too.
- **Card 4, a `discussion:` block in a worktree or hub `loom.yaml` warns**: reachable through `warnUnknownKeys` (`internal/configengine/config.go:335`). `refuseMovedKeys` at `config.go:307` no longer fires, since the loom table drops the key.
- **Card 4, `tapestryPlanKeyWayForward` names `jacquard`**: reachable on the path that exists today (`RetiredWayForward`, `internal/loomengine/config.go:745`).
- **Card 4, `perchHardCap` choosing `MotifConfigSpec`**: reachable when `motif.discussion.hard_max_bounces` is non-zero. With the shipped value of 0 it falls back to the loom owner, as the card states (`internal/loomcli/circling.go:446-451`).
- **Card 4, `AutonomyForcedSetting(module, key)` forcing `motif.discussion.interactive`**: reachable through `autonomySettingLookup` (`internal/loomcli/wiring.go:1501-1508`) once the lookup passes the module.
- **Card 5, `CheckModuleName("tapestry")`**: reachable through Card 7's check in `Command`, which runs before the `--resolved` and edit branches (`internal/configcli/configcli.go:701-705`).
- **Card 5, `PrepareRunSettings` refusing a retired-module leaf or a moved-away key**: reachable from the board write, `validateRunSettings` (`internal/boardcli/runsettings.go:223`), which moves nothing first. Every other caller either moves first or goes through `LayerRunSettings` or battenshed (Card 9). The grep found no read caller that skips the move.
- **Card 5, `CheckSettingKey` refusing retired and moved-away names**: reachable through `SettingLookup` (`internal/configreg/settinglookup.go:66`), its only production caller, when a recipe row names an old reference.
- **Card 5/7, `checkProfilesWrite` through `CheckWrite`**: reachable.
  - `lym config profiles --set` at the hub-wide default layer goes `setHubWide` → `checkHubModule`.
  - The editor save goes `copyStagedToHub` → `checkHubModule` (`internal/configcli/hubwide.go:386-392, 521-528`).
- **Card 5, `checkProfiles` moving names in memory**: reachable as the profiles module's `CheckLoad` (`internal/configreg/runsettings.go:235-249`).
- **Card 6, the retired hub-base stub branch**: reachable. A hub `tapestry.yaml` holding keys reaches it through the walk, the clone (`clone.go:73`), `lym fabric reconcile` (`fabric.go:705`) and `reconcileDefaultLayer`.
- **Card 6, removing a retired module's file at the worktree or local layer**: reachable through `ReconcileAll`, which the walk (`walk.go:402`), the clone (`clone.go:122`) and `lym config reconcile` (`configcli.go:596`) call.
- **Card 6, an emptied `loom.yaml` at a base layer becoming the header-only base**: reachable with a hub `loom.yaml` holding only `discussion:`.
- **Card 6/7, the `RemoveRetiredStubs` removal**: reachable only through `reconcileDefaultLayer`, as the bound says.
  - The removal sits in `ReconcileHubWideAt` itself, not in the per-entry pass, so a keyless stub still reaches it although its leaf table is empty.
  - `CommitWritten` stages the deletion (`internal/fabricengine/bolt.go:49`).
- **Card 6, a `FileError` with an empty `Module` for a retired file**: reachable with an unparsable `tapestry.local.yaml`.
- **Card 7, refusing `lym config tapestry` ahead of the unknown-subcommand refusal**: reachable (`configcli.go:701-705`).
- **Card 8, the de-duplicated commit list**: reachable. At the hub and in a worktree, both the cross result and the owning module's own move report an applied `jacquard.yaml` or `motif.yaml`.
- **Card 8, the D3 restore after a failed walk, through the input the card plans**: **not reached** (finding 1).
- **Card 9, moving old names in the run seed**: reachable through `battenshed/seamchild.go:152` → battencli's `prepareRunSettings`.
- **Editor saves of an old cross-module name at the worktree or default layer**: the write site the cards guard elsewhere recurs here unguarded (finding 2).

**Findings**

1. **MEDIUM · design** · `_lym/plan/08-hubreconcile-walk.md` (`TestEnsure_MovesKeysAcrossModules`, last step).
   - The failed-walk step breaks the walk with an unparsable worktree `drift.yaml`.
   - `drift` is a hub-wide module, so the walk never reads a worktree file of it and does not fail. The D3 restore of `tapestry.local.yaml`, which the step means to pin, is never reached.
   - Evidence: `internal/configreg/configreg.go:161` (`drift` … `HubWide: true`); `internal/configsync/configsync.go:228-242` (a hub-wide module gets only its local file reconciled).
   - Fix: break the file of a per-worktree module the cross pass does not read, such as `weaver.yaml`. The existing failed-walk step uses `a: [unclosed` in loom (`internal/hubreconcile/ensure_integration_test.go:1430`), but loom is a file the cross pass reads.
2. **MEDIUM · decision** · `_lym/plan/02-configengine-cross-moves.md` (`configengine#Set`, `ValidateLocal`).
   - D5 says every place a person or agent writes a key refuses an old name. The cards guard `--set` at every layer and the editor save at the local layer only.
   - Two editor saves can write a `discussion:` block into `loom.yaml`, and the load only warns, so the save succeeds and the value is silently ignored:
     - an editor save of `lym config loom` at the worktree layer;
     - an editor save with `--layer default`, through `editHubWide` → `copyStagedToHub` → `validateHubFile` → `Load`.
   - An in-module old name in the same save is refused by the load's `refuseMovedKeys` (`internal/configengine/config.go:260, 307-323`). A cross-module name reaches only `warnUnknownKeys` (`config.go:335-366`; `internal/configcli/hubwide.go:525`).
   - Fix: the parent rules whether editor saves count as write places under D5. If they do, a check after the save refuses a `MovedAway` key at those layers too.

Tool calls:
1. Grepped the production callers of `PrepareRunSettings`, `LayerRunSettings`, `profiles.Settings` and `CheckSettingKey`, and the failure fixtures in `ensure_integration_test.go`. My context lacked the full set of settings-block readers and the input the existing failed-walk step uses.

No throwaway repository was created.
