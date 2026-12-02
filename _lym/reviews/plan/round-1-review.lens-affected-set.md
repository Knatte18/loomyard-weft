```yaml
lens: affected-set
outcome: reported
```

**Affected-set lens — per change: the set found, and the cards that cover it**

1. Card 4 removes `loomengine.tapestryModule` and moves its readers onto `JacquardModule`: the set is `twill.go:78` `planLensDirective`, `review.go:172` `loomSegmentModelSource`, `review.go:338` `resolveAssistModels`, `parts.go:90` `PartsTable`, `partsplan.go:123,149` `PartsPlanTable`, `keys.go` `FullKeyName`, `config.go` `tapestryPlanKeyWayForward`, and `tapestry.go` throughout. Card 4 covers it. `caps.go:25` names `tapestry.yaml` in a comment; it is a file name, not a key, and no card lists it.
2. Card 4 rewrites the hard-coded `"tapestry"` module reads at `loomcli/validate.go:443`, `loomcli/circling.go:430`, `shuttleparity/seats.go:188`, `battencli/wire.go:862`, `fabriccli/merge_verbs.go:43` and `loomshed/weaver.go:44`. Card 4 covers them through `validatePartsCmd`, `perchHardCap`, `loomConfigOf`, `pairImplementer`, `websterInFlightWarnings` and `implementerGuard`.
3. Card 4 drops `discussion:` from loom's template, gives `Config.Discussion` the tag `yaml:"-"`, and makes `LoadConfig` need a `motif.yaml` base. The set is:
   - every test fixture that writes a loom base and then loads loom;
   - every reader that unmarshals the loom template into `loomengine.Config`: `loomcli/arm.go:434` (`loomReviewBudget`) and `loomcli/specfill_test.go:56`;
   - `smoke_helpers_test.go:131` (`fastDeadlineLoomConfig`), whose replacement of `timeout_min: 480` targets the discussion block.

   Card 4 covers this set partly (finding 1).
4. Card 4 changes the registry's modules (`tapestry` becomes `jacquard`, and `motif` is added). The set is the configreg tests, `TestNames`, the configcli tests and `TestMenu`. `TestMenu` selects a module by `slices.Index(configreg.Names(), "batcher")`, so the renames do not break it (`configcli_test.go:364`). Cards 4 and 7 cover the set.
5. Card 4's `MoveSettings` now moves keys across modules. The set is:
   - `hubreconcile`'s `carryMovedRunSettings`;
   - `configsync`'s `moveBlocks`, with the test that reads `testdata/profiles-flat.yaml` (`TestReconcileHubWideAt_SeedOnlyFileFollowsItsTemplate`, `configsync_test.go:882`);
   - `TestMoveSettings`.

   Card 4 covers it.
6. Card 5 refuses old names on write and moves them in memory in `checkProfiles`. The production callers of `PrepareRunSettings` and `LayerRunSettings` are `boardcli/runsettings.go:223`, `battencli/runsettings.go:43,49`, `battenshed/seamchild.go:152` (through the battencli seam) and `checkProfiles`. The test fixtures are `stepRunSettings`, `TestProfilesCheckLoad`, `TestPrepareRunSettings` (configreg and battencli) and the shedbuild entry-gate tests through `CheckSettingKey`. Cards 4, 5 and 9 cover them. The testdata of `blockrecipes_test` goes through `shedbuild.Parse` and is not refused.
7. Card 6 adds cross results that carry a retired module and removed files to `ReconcileAll` and `ReconcileHubWideAt`. The set is:
   - `hubreconcile`'s `reconcileHubWide` and `reconcileWorktree` (Card 8);
   - `configcli`'s `reconcileDefaultLayer` and `runReconcile`'s envelope (Card 7);
   - `fabriccli/fabric.go:705` (`ChangedFilesRel`, which works as it is);
   - `fabriccli/clone.go:122-129`.

   Cards 6, 7 and 8 cover the set but not `clone.go` (finding 2).
8. Card 4 changes the signatures of `AutonomyForcedSetting`, `askParentSetting` and `baseParentSeat`. The set is `loomcli/wiring.go:1506`, `config_test.go:1306` (`TestApplyAutonomy`), `parentseatwiring.go:62,76,98` and `TestAskParentSetting_ReadsTheBooleanSetting`. Card 4 covers it, and no other caller exists.
9. Card 9 moves old names in the run seed. The set is the callers of `prepareRunSettings`, through the battenshed seam. Card 9 covers it.

**Findings**

1. **MEDIUM · design · `_lym/plan/04-jacquard-motif-modules.md`:** Card 4's target enumeration misses two tests and helpers its change breaks.
   - The card says the tree's tier0 tests pass after it, but its rule "every helper that writes a `loom.yaml` base" rests on a target list with two members missing.
   - (a) `internal/loomcli#TestSpecFor_FillsRunIdentityForSelf` (`internal/loomcli/specfill_test.go:54-66`) unmarshals `loomengine.ConfigTemplate()` into `loomengine.Config`. It asserts that each review row's `MaxBounces` equals `template.Caps(perch).Soft`.
     - Once `Config.Discussion` takes `yaml:"-"` and the block moves to `motif.yaml`, the Discussion perch's expected value falls back to `loom.review.max_bounces`, which is 3 (`template.yaml:34`).
     - The card's `loomReviewBudget` sets the Discussion row from the motif template's `discussion.max_bounces`, which is 2 (`template.yaml:16`). The test therefore fails on the Discussion-Review row.
   - (b) `internal/loomcli#seedLoomConfigWithFriction` (`internal/loomcli/wiring_test.go:82`, used at `:992`) writes a `loom.yaml` base that a strict `LoadConfig` reads, and now needs a `motif.yaml` beside it. The card lists `webstercli#seedLoomConfigWithFriction` but not the loomcli helper of the same name.
   - Fix: add both to Card 4's Edit targets. `TestSpecFor` reads the Discussion perch's expected soft cap from `MotifConfigTemplate()`, and `seedLoomConfigWithFriction` writes `motif.yaml` beside `loom.yaml`.
2. **LOW · consistency · `internal/fabriccli/clone.go:122-129`:** no card covers the clone's mutation record of Card 6's removal results (`06-configsync-cross-pass.md`).
   - The clone records a `KindFileWritten` mutation for every applied worktree-layer result, with `ConfigFile(res.WeftBase, r.Module)`.
   - Card 6 now returns an applied worktree result for a `tapestry.yaml` it removed, so the clone's mutation record calls a deleted file written.
   - Fix: Card 6 or Card 8 lists `fabriccli#CloneAndWire`, and the clone records a removal as its own kind or leaves it out of the written list.

Tool calls:
1. Grepped the production callers of `PrepareRunSettings`, `LayerRunSettings`, `MoveRunSettings`, `CheckSettingKey`, `baseParentSeat` and `askParentSetting`, the readers that unmarshal the loom template, and the users of the two testdata files. The manifest held their definitions but not every caller.
2. Listed the test files that write `loom.yaml` or the loom template, each mapped to its enclosing function, and read `blockrecipes_test`'s testdata use and an excerpt of `specfill_test`. This was the fixture search the lens needs.
3. Checked the remaining `loom.yaml` writers (arbiterstop, darnrecipe, hardencli, landingshed, fabriccli, hubforge), the production callers of `LoadConfig` and `configcli_test` near line 1050. This settled which fixtures take a strict loom load.
4. Read `TestMenu`'s selection rows, the `max_bounces` values in the loom template, the callers of loomcli's `seedLoomConfigWithFriction`, and how hubforge seeds a hub. This confirmed finding 1 and ruled out a break in menu numbering.

No throwaway repository was created.
