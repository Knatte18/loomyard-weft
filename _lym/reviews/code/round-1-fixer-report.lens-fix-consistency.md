```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set (commits b73c0276e, 657ba3376) against its siblings.

1. **MEDIUM**: `accountpick.go`, `firstSessionKindAndModel`, and `docs/reference/claude-accounts.md` ("It reads the settings with the task's run profile and run settings laid over the hub's, as Seed-Child lays them").
   - The overlay covers only `SettingLookup`. The twin read, `modelspec.LoadRegistry(dirs)`, still reads the prime's layers and ignores `documents["models"]`.
   - `models` is local-settable: `internal/modelspec/load.go:18-35` says "the local layer may hold them and any alias of its own", with `CategoryNone` aliases. So a task's profile or `run_settings` may redefine `opus`, `sonnet` or `sol`, or add an alias.
   - In that case the reader reserves the wrong model or engine, or finds an unknown alias and reserves nothing, while the seeded run resolves it from its local layer.

2. **MEDIUM**: the same doc sentence and the `firstSessionKindAndModel` comment ("lays ... over the settings prime reads, as the run's seeding lays them").
   - `fabricengine.ConfigDirs(prime)` includes the prime's untracked local layer. Seed-Child's documents replace the task worktree's local layer (`RemoveLocalOverrides` drops the others), so no task run reads the prime's local files.
   - A prime-local `darn.writer`, `drift.enabled` or `shed.driver_kind` therefore changes the reservation but not the run.
   - F2's Issue text states this premise ("The prime's anchor also stacks the prime's own worktree and local files, which no task worktree reads"), and the fix leaves the local-layer half of it in place. "As Seed-Child lays them" and the doc's "the hub's" settings overstate what the code does.

3. **LOW**: the `FirstSessionOf` doc comment in `internal/loomrecipe/firstsession.go` ("a row that may launch a session whose model no setting names, which a dependent run's plan-ahead check row is").
   - A setting does name that model: the Ahead-Check row has `model_setting: jacquard.plan_ahead.check_model` plus a fallback (`contracts/recipes/jacquard-recipe.yaml`, Ahead-Check row).
   - The sibling text in `loomrecipe/doc.go` and `claude-accounts.md` says "no one setting names". The `firstSessionKindAndModel` comment has the same "no setting names" wording.

4. **LOW**: `firstRunDriver` in `accountpick.go` and its twin, Seed-Child's `childDriverKind` (`arm.go:154-162`).
   - The twin reads `sheddriver.LoadConfig`, where "an absent file in every layer resolves the template". The new reader uses the strict `configreg.SettingLookup` (`configengine.Load`), and `firstsession_test.go` notes that "A setting is read only where its module's config file exists".
   - On a hub with no `shed.yaml` layer file, seeding would resolve a driver while the reader errors and every start reserves no kind or model. I did not verify whether a reconciled hub can lack that file.

5. **LOW**: the `internal/battencli/runsettings.go` header ("runsettings.go holds Seed-Child's prepare step. ... marks each refusal for the Stuck route").
   - The admission path now calls `prepareRunSettings` too, and there a refusal is only logged, with no Stuck route. The header is stale as a description of the function's use.

I found no stale twin in the `FirstSessionOf` callers, the `EngineAheadCheck` rename, or the `shedrecipe` doc wording.

Tool calls (1 of 6):
1. A grep over docs and `internal` for other reservation and first-session statements, plus `modelspec/load.go`'s `ConfigSpec` and `LoadRegistry`: my context lacked the sibling statements and the registry's layer rules. No throwaway repository was created.
