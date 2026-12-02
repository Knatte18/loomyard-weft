```yaml
lens: repo-invariants
outcome: reported
```

**Repo-invariants lens: per card, each invariant checked**

- **Card 1 (yamlengine-area-moves)**
  - Seams: none added. Held.
  - Tier: `TestMoveBetween` is tier0, beside `TestMoveKeys` in the tier0 file `move_test.go`. Held.
  - Docs: the card extends `yamlengine/doc.go` to name the new functions. Held.
  - Order: additive. Held.
- **Card 2 (configengine-cross-moves)**
  - Seams: the card adds `Spec.CrossMoves` and `Spec.MovedAway`, and no `//lym:seam` marker names `configengine#Spec` (only `#Dirs`). Held.
  - Docs: `configengine/doc.go:80-86` says every layer refuses an old name, which stays true for `MovedKeys`, and the card extends the doc. Held.
  - Order: additive. Held.
- **Card 3 (rename-jacquard-files)**
  - Order: the embed line is the only change, so the package builds. `TestRegistration_MatchesDeclarers` keys `ConfigTemplate` declarers by package, not by file name. Held.
- **Card 4 (jacquard-motif-modules)**
  - Seams: no struct field added. Held.
  - Tier: the new `motif_test.go` holds tier0 tests only. Held.
  - Tier: `TestLoadConfig_WarnsOfADiscussionBlockInLoom` sits in the tier0 file `config_test.go`. It does not run in parallel, and the card justifies that. Held.
  - Docs: loomengine has no `doc.go`. The card lists `runprofile/doc.go` and `loomcli/doc.go`. Held.
  - Docs: the card lists `TestModules_EveryTemplateKeyClassified` (its `wantLocalDenied` table). Held.
  - Docs: `TestRegistration_MatchesDeclarers` is unaffected, because `MotifConfigTemplate` is not named `ConfigTemplate` (`registration_test.go:20,57`). Held.
  - Order: the card depends only on Cards 1 and 2. No hubreconcile test names an old key, so the batch's tier1 run is unaffected. Held.
- **Card 5 (configreg-old-names)**
  - Seams: the new `Module.CheckWrite` is not fingerprinted, and nothing reflects over `Module`; `configreg_test.go:262` reflects only on the function pointer `m.Spec`. Held.
  - Docs: `configreg/doc.go:18-24` stays true, and the card extends it. `boardcli/doc.go:47` stays true. Held.
  - Order: no configcli test asserts that a profiles set refuses an in-module moved key. Moving that key in `checkProfiles` before Card 7 lands therefore breaks no gate. Held.
- **Card 6 (configsync-cross-pass)**
  - Seams: nothing reflects over `HubWideOptions.RemoveRetiredStubs`. Held.
  - Tier: both new tests are tier0, in the tier0 file `configsync_test.go`. Held.
  - Docs: the card edits the sections of `PATTERN-config-layers.md` that D7 names, the `PATTERN.md` line and the `configsync.go` header. Held.
- **Card 7 (configcli-old-names)**
  - Tier: the tier0 rows go in the tier0 file `configcli_test.go`, and the subtests go in the tier1 integration test. Held.
  - Docs: the card extends `configcli/doc.go`. Held.
  - Order: depends on Cards 5 and 6. Held.
- **Card 8 (hubreconcile-walk)**
  - Tier: tier1, in the tier1 file `ensure_integration_test.go`. Held.
  - Docs: `hubreconcile/doc.go:43-48` stays true, and the card extends it. Held.
  - Own gate: **broken** (finding 1).
- **Card 9 (batten-run-seed-moves)**
  - Docs: battencli has no `doc.go`. `battenshed/seamchild_test.go:398` injects its own `prepareErr`, so the card's change does not reach it. Held.

**Findings**

1. **BLOCKING · consistency** · `_lym/plan/08-hubreconcile-walk.md` (the failed-walk step of `TestEnsure_MovesKeysAcrossModules`)
   - The step means to fail the walk with "a worktree file of a module the cross pass does not read, such as `drift.yaml`, that does not parse".
   - `drift` is a hub-wide module, so the walk never reads a worktree `drift.yaml` and does not fail.
   - The step's assertion that `tapestry.local.yaml` keeps its bytes then fails, because the pass moves the file. The card cannot pass its own batch gate.
   - Evidence:
     - `internal/configreg/configreg.go:161` registers `drift` with `HubWide: true`.
     - `internal/configsync/configsync.go:228` (`if !m.HubWide`) reconciles a worktree file only for per-worktree modules.
     - `internal/configengine/layers.go:141` gives a hub-wide module a worktree layer only when `Board` is empty.
   - Fix: break the worktree file of a per-worktree module instead, such as `reed.yaml` or `orch.yaml`. `ReconcileAll` reads that file in the module's own turn, after the cross pass, so the walk fails and the restore runs.

No throwaway repository was created.

Tool calls:
1. Grepped the `//lym:seam` markers and `reflect` uses, the head of `keynames_enforcement_test.go`, and the configcli moved-key rows: to check that new struct fields are covered by seam markers and that Card 5's order is safe.
2. Read the `reflect` site in `configreg_test.go` and the `doc.go` texts of hubreconcile, configreg, configengine, configcli, boardcli and yamlengine: to check for package docs a card falsifies.
3. Read `configreg_test.go:240-290`, and grepped `registration_test.go` and the embeds: to check the registry invariants against Cards 3 and 4.
4. Read `registration_test.go` whole: to confirm the declarer scan ignores the new template function names.
5. Grepped the pattern, contracts and doc files for descriptions of move tables and `PrepareRunSettings`: to find doc text no card lists.
6. Grepped the specs and battenshed for the refusal text of moved run-settings keys: to check Card 9 against documented behaviour.
