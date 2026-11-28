```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, which maps each behaviour the diff adds or changes to the test row that would fail if it broke.

**Per-behaviour list**

1. `batcher.Named` resolves a profile by name; an empty name or `identity` gives the identity batchifier; layers merge by name. Pinned by `TestNamed`: `templateProfileResolvesByName`, `emptyNameOnTemplateResolvesIdentity`, `identityWithoutProfilesResolvesIdentity`, `operatorProfileAddsToTheTemplates`, and the `hubStack/*` rows (`internal/batcher/config_test.go`).
2. An unknown name is refused naming the chooser key. Pinned by `TestNamed/noSuchProfileNamesTheChooser`.
3. A retired `active` is refused, in a worktree file and in the repo default, and an empty value is refused too. Pinned by `TestNamed`: `retiredActiveIsRefusedNamingTheImplementerKeys`, `retiredEmptyActiveIsRefusedToo`, and `hubStack/retiredActiveInRepoDefaultNamesDefaultFileAndDefaultLayerReconcile`.
4. A retired `active` in the local override layer is admitted by the layer and then refused by the load. **None.**
5. `LoadProfiles` builds every profile and refuses a bad profile or `active`. Pinned by `TestLoadProfiles`.
6. The batcher module's `CheckLoad` is now `LoadProfiles`, so `lym config batcher --set` refuses a profile that no implementer names. **None** at the registry or CLI level. `configsync_test` calls `LoadProfiles` directly, not `CheckLoad`.
7. `RetireActive` rewrites the file and writes the report line. Pinned by `TestRetireActive` (`internal/batcher/reinterpret_test.go`). A non-scalar or null `active` value is not covered.
8. The batcher reinterpretation is registered in `configreg` and applied by the hub walk. **None.** Grep finds `RetireActive` and `RetiredActiveReinterpretationID` only in `reinterpret_test.go`, and there is no batcher row in `hubreconcile` or `configreg` tests.
9. Run settings that set `batcher.active` are refused through `RetiredWayForward`. **None.** `internal/configreg/runsettings_test.go` has `wantWayForwardOf` rows only for `plan_max_bounces`, `driver_kind` and `arbiter` (lines 72, 290, 298).
10. The loomcli Preflight closure loads `weaver.yaml` and resolves both implementers' profiles. Partly pinned: `internal/loomcli/wiring_test.go:194-198` asserts only nil over the default config. A broken `weaver.batch_profile`, a broken webster profile, and a `weaver.yaml` load failure: **none.**
11. Preflight's batchifier way-forward text now names both implementer keys. Only tautological: `internal/preflightshed/preflight_test.go:98,245` build the expected reason from the same `batchifierWayForward` variable.
12. The Webster producer resolves `deps.Config.BatchProfile`, and its Stuck reason names `webster.batch_profile`. Pinned by `TestGateRows_StopsNameAWayForward/BrokenBatcherConfigWebster` (`internal/loomshed/gates_test.go`, literal way forward, then Done after the profile is defined).
13. The Weaver producer resolves `deps.Config.BatchProfile`. Pinned by `TestWeaverProducer_Call/BrokenBatcherConfigIsStuckAndSpawnsNothing`. Its Stuck reason naming `weaver.batch_profile`: **none**, since the row checks only the prefix (`internal/loomshed/weaver_test.go`).
14. The webstercli hub wiring resolves `webster.batch_profile`. Pinned by `TestPersistentPreRunE_BatcherSelection/unknown batcher fails fast`.
15. The webstercli standalone wiring resolves `webster.batch_profile`. **None**: a default would resolve identity instead of `wide` and nothing would catch it.
16. The loomcli wire-time `batcher.Named` uses webster's profile. Weak: `TestWire_DefaultConfig` asserts only that `Batcher` is non-nil, so passing `""` would still pass.
17. The webster template default `batch_profile: wide` is pinned by websterengine `TestLoadConfig`; the weaver default `identity` and the Haiku-led ladder are pinned by weaverengine `TestLoadConfig` and `TestResolveLadder`.
18. `batch_profile` is classified in both specs. Pinned by `TestModules_EveryTemplateKeyClassified`, per `PATTERN-config-layers`.
19. Loosened checks: none found. The removed `activeSetOnlyInRepoDefaultSelectsItsProfile` row covered behaviour the diff retires, and the `ErrInvalid` check moved into `assertLoadError` unchanged.

**Findings**

- **MEDIUM**, design: `internal/configreg/configreg.go:149`. Nothing pins the batcher reinterpretation's registration or its apply by the hub walk, so dropping it would leave every upgraded hub's base `batcher.yaml` refusing every load while all tests pass. The beam module has such a registration test (`internal/configreg/configreg_test.go:28`); batcher has none, and grep finds `RetireActive` only in `internal/batcher/reinterpret_test.go`.
- **MEDIUM**, design: `internal/batcher/config.go:112-114` (`RetiredWayForward`). The new run-settings refusal of `batcher.active` has no row in `internal/configreg/runsettings_test.go`, whose `wantWayForwardOf` rows are only at lines 72, 290 and 298.
- **MEDIUM**, design: `internal/loomcli/wiring.go:826-836`. The Preflight closure's new paths have no test: a `weaver.batch_profile` naming no profile, a broken webster profile, and a `weaver.yaml` that fails to load. `internal/loomcli/wiring_test.go:194-198` checks only nil over the defaults.
- **LOW**, design: `internal/loomshed/weaver.go:92`. No test pins that the Weaver row's Stuck reason names `weaver.batch_profile`; passing webster's key would still pass `weaver_test.go`'s prefix-only check. The Webster counterpart is pinned literally in `gates_test.go`.
- **LOW**, design: `internal/preflightshed/preflight.go:100-102`. The changed way-forward text is asserted only through the same variable (`internal/preflightshed/preflight_test.go:98,245`), so it is tautological. It should assert a literal naming `webster.batch_profile` and `weaver.batch_profile`.
- **LOW**, design: `internal/webstercli/wiring.go:316` and `internal/loomcli/wiring.go:691`. No test fails if either call site ignores the configured profile, because an empty profile still resolves identity and `TestWire_DefaultConfig` checks only that `Batcher` is non-nil. A row should assert the default resolves `wide`.
- **LOW**, design: `internal/batcher/config.go:105-108`. The `ConfigSpec` doc claims a local file holding `active` reaches the load's refusal; no row seeds a local override file (`TestNamed` seeds only worktree and repo-default files).
- **LOW**, design: `internal/batcher/reinterpret.go:42`. `RetireActive` with a non-scalar or null `active` value, where `held` is `""`, has no row in `TestRetireActive`.
- **LOW**, design: `internal/configreg/configreg.go:149` (`CheckLoad: checkLoad(batcher.LoadProfiles)`). No test pins that a config write leaving an unnamed profile unbuildable is refused; `internal/configsync/configsync_test.go:370` calls `LoadProfiles` directly.
- **NIT**, consistency (test economy): `internal/webstercli/verbs_test.go` row "a batcher.yaml still setting the retired active key". It duplicates the existing "a batcher profile carrying master_base" row's coverage of `configLoadError`'s `ErrRetiredKey` mapping, and the `active`-specific text is already pinned by `TestNamed/retiredActiveIsRefusedNamingTheImplementerKeys`.

**Tool calls**

1. Grepped the tests for the reinterpretation ID, `RetireActive`, batcher `active` in the `configreg`/`configcli`/`hubreconcile`/`configengine` tests, `PreflightBatcher`, and webstercli standalone batch tests: the manifest did not cover which tests reach these sites.
2. Grepped the `configreg` run-settings tests for `RetiredWayForward` rows, the `hubreconcile`/`configcli` tests for batcher, and the batcher tests for local files: needed to confirm the run-settings, walk and local-layer coverage.
3. Listed the `wantWayForwardOf` rows in `runsettings_test.go`: needed to confirm there is no batcher row.
