```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. Do the planned test rows reach the branches they claim, fail when the code is wrong, and avoid repeating existing tests?

**BLOCKING**

1. **Card 8, `TestEnsure_MovesKeysAcrossModules`: the local fixture uses a key the motif local layer refuses.**
   - The fixture's `loom.local.yaml` holds `discussion: {lenses: twill-discussion}`. After the walk, the card asserts that a load of `motif` in the pair returns `discussion.lenses`.
   - `discussion.lenses` is classified `guard` (`internal/loomengine/config.go:680`). Card 4 carries the discussion categories into `MotifConfigSpec`, so `ValidateLocal` refuses the moved `motif.local.yaml` (`internal/configengine/layers.go:329-331`).
   - The load fails, so the assertion can never pass.
   - Fix: use a CategoryNone leaf in the local file, such as `timeout_min` or `review_ask_parent`.

2. **Card 7, `TestConfigOverRealHub` local-reconcile subtest: same defect.**
   - The pair's `loom.local.yaml` holds `discussion: {reviewer_fan: full, max_bounces: 1}`, and the card asserts "a load of `motif` returning both values".
   - `discussion.reviewer_fan` is `guard` (`config.go:689`), so the motif local layer refuses it and the load fails.
   - Fix: use CategoryNone leaves only, for example `max_bounces` and `timeout_min`.

3. **Card 4, new `TestLoadConfig_Loads` row (D5 warning): the fixture lacks a motif base.**
   - The row's board dir holds only a `loom.yaml` base, yet it asserts the load succeeds with `cfg.Discussion` at the motif template value.
   - Card 4 makes `LoadConfig` call `LoadMotifConfig` strictly through `loadResolved`. With a board dir told and no board `motif.yaml`, `load` returns `missingBaseError` (`internal/configengine/config.go:239-242`).
   - The same holds for every existing standalone row that seeds only `loom.yaml` through `seedLoomConfig` (`internal/loomengine/config_test.go:32`). The header says each test seeds "only a _lym/config/loom.yaml file" (`config_test.go:3`).
   - Card 4 lists `seedLoomConfig` under Edit but never says it also seeds `motif.yaml`.
   - Other fixtures that seed loom and drive `LoadConfig` or `wire` are not all listed: `internal/loomcli/wiring_darn_test.go`, `internal/webstercli/wiring_test.go` and `internal/hubforge/hub_test.go` are missing.
   - Fix: state that the row and `seedLoomConfig` write a motif base beside `loom.yaml`, and list the remaining fixtures.

4. **Card 6, `TestReconcileHubWideAt_MovesAcrossModules` acceptance row: no loom base for the load.**
   - The row asserts that `loomengine.LoadTapestryConfig` over `configengine.Dirs{Board: boardDir}` returns 2.
   - `LoadTapestryConfig` also loads `loom` strictly (`jacquard.go`, formerly `tapestry.go:331-335`, `loadResolved(dirs, ConfigSpec())`).
   - The row's board dir holds only `tapestry.yaml`. `SeedDefaults` is off, so no `loom.yaml` is seeded, and the load fails with a missing loom base.
   - Fix: the row must also commit a header-only `loom.yaml` in the board dir.

5. **Card 6, `TestReconcileAll_MovesAcrossModules` standalone row: the asserted end state cannot hold.**
   - The row asserts that a standalone worktree `loom.yaml` holding only `discussion: {max_bounces: 1}` "becomes the header-only base".
   - After the cross pass, `ReconcileAll` runs `loom`'s own turn through `reconcileBaseWorktreeFile`. That turn fully reconciles a standalone base and writes the merged template whenever keys are added (`internal/configsync/configsync.go:324-343`).
   - After `ReconcileAll` the file is the full loom template, not the header. The assertion fails, or it only holds if it inspects the pass's intermediate result.
   - Fix: assert the cross result's `Moved` line and that `loom.yaml` no longer holds `discussion`.

**MEDIUM**

6. **Card 8: the named helper cannot write the run_settings fixture.**
   - The card writes the board entry's `run_settings` (`tapestry.implementer` and `loom.discussion.max_bounces`) "with `commitOldRunSettings`".
   - That helper takes no content argument and always commits `{"loom":{"code_max_bounces":2},"drift":{"scope":"full"}}` (`internal/hubreconcile/ensure_integration_test.go:1209-1213`).
   - The card lists no new or changed helper, so the row's input cannot be produced as written.
   - Fix: write `board.json` inline with `gitkit.CommitFile`, or list a re-signed helper.

7. **Card 4, D5 warning row: `logcapture.Capture` inside a parallel test.**
   - `TestLoadConfig_Loads` and its subtests call `t.Parallel()` (`config_test.go:210,214,219,283…`).
   - `logcapture.Capture` repoints the process-global logger output and restores it in Cleanup (`internal/testkit/logcapture`, `Capture` doc).
   - Inside a parallel row it captures or loses other rows' output and races on the restore, so "holds one warning" is not deterministic.
   - Fix: the row must run in a non-parallel test, or the card must name the global state it touches.

8. **Card 8: the mail assertion is too vague to fail when the pass's lines are missing.**
   - "`orchMail` holds the moved lines" names no line.
   - Without a literal line, such as `moved tapestry.plan.max_bounces to jacquard.plan.max_bounces` in the moved-keys notice, the assertion does not pin D2's claim that the walk's mail carries the pass's lines.

**LOW**

9. **Card 5 row repeats Card 2's `TestSet` row.**
   - Card 5's `TestOldNamesRefusedOnWrite` row "`configengine.Set` over the registered `loom` spec … `discussion.reviewer_fan`" reaches the same `Set` branch.
   - Card 2's new `TestSet` row (`internal/configengine/set_test.go:25`) already pins that branch over a hand-built spec. Keep one.
   - The acceptance criterion asks for the broad configreg test, so Card 2's row is the redundant one.

10. **Card 6 acceptance row: exact-byte assertion on `jacquard.yaml` is fragile.**
    - It asserts the file is "`SparseBaseHeader` followed by that one unit in block style".
    - `MoveBetween` re-marshals through `yaml.Marshal`, whose indentation, four spaces by default, and handling of the header comment are not stated anywhere. An exact-byte assertion may pin incidental formatting.
    - Assert the parsed value and the header prefix instead.

11. **Card 6 local row uses a guard key.**
    - The row moves `discussion: {reviewer_fan: full}` into `motif.local.yaml`, a file every later load refuses (finding 1).
    - The row asserts file content only, so it passes, but the fixture is a state no working setup holds.

12. **Card 9 profile-`light` row: which profiles source the row uses is unstated.**
    - `TestPrepareRunSettings` writes `profilesYML` per row (`internal/battencli/runsettings_test.go`).
    - The card does not say whether the row uses the shipped template or its own `profilesYML`, so "laid over the profile's `jacquard` module values" has no literal expected value.

Calls made:
- Grepped `configengine` test packages for `TestSet` and `TestValidateLocal`, the body of `commitOldRunSettings`, the logcapture API, the `lenses` fan names and the `config_test.go` header. My context lacked the helper bodies and the fan list.
- Grepped for test fixtures that seed loom and load it, `t.Parallel` in `TestLoadConfig_Loads`, and hubforge seeding. My context lacked which fixtures `LoadMotifConfig`'s new strict base would break.
