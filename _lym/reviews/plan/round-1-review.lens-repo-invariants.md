```yaml
lens: repo-invariants
outcome: reported
```

Task: repo-invariants lens. For each card I checked test seams and tier tags, doc text the card makes false, and whether the card can pass its own gate given the cards before it.

**Per-card list**

- **Card 1 (prime-of-hub)**
  - Seams: no shared struct gains a field, and no test file is added. Held.
  - Docs: the card edits `internal/hubgeom/doc.go` itself. `internal/machinecli/doc.go` never names `primeOfHub`. The machinecli deviation in PATTERN-cli-cobra already names `hubgeom`. Held.
  - Order: `PrimeOfHub` is reachable from main through machinecli, so the tier1 test-only-code guard passes. Held.
- **Card 2 (view-config-module)**
  - Seams: the card lists `TestModules_SeedOnlyAndHubWideFlags` and `configStrictnessDegradingSet`. The cross-pair category gives the module no local keys, so `TestModules_EveryTemplateKeyClassified` needs no entry. `TestRegistration_MatchesDeclarers` and `TestNames` pass through the registry. Held.
  - Docs: the card lists the PATTERN-config-layers strictness list and `docs/overview.md`. Held.
  - Order: viewconfig is reachable through configreg. Held.
  - Risk: the `lym config` help text embeds the hub-wide list and every module name. Registering `view` grows it by about 12 bytes against the 2000-byte cap. Not verified; see finding 3.
- **Card 3 (hubview-layouts-panels)**
  - Seams: `TestValidateLayouts` is tier0 and `testmain_test.go` is untagged. Held.
  - Docs: the card creates `doc.go` and lists the overview line. Held.
  - Order: its functions have no caller from main until card 7. The card touches no cmd/lym file, so its own gate may not run the guard. Held for its own gate.
- **Card 4 (hubview-server)**
  - Seams: `TestServer` is tier0. Held.
  - Docs: the card edits `doc.go`. Held.
  - Order: same as card 3. Held for its own gate.
- **Card 5 (hubview-lifecycle)**
  - Seams: `TestRun` is tier0. Held.
  - Docs: the card lists `lymdirs/doc.go`, PATTERN-lym-files and PATTERN-daemon-wakeups. Held.
  - Order: broken; see finding 1.
- **Card 6 (viewcli-hub-list)**
  - Seams: `TestListHubs` is tier1. Card 7 adds a tier0 and a tier1 test to the same package. Because each test file may name one tier only, they must sit in separate files. No card names the files, which is acceptable.
  - Docs: the card creates `doc.go`. Held.
  - Order: card 6 touches no cmd/lym file. Held for its own gate.
- **Card 7 (viewcli-verbs)**
  - `excludedModules`, the PATTERN-cli-cobra deviation, the research preamble and its README entry, and registration all held.
  - Broken: the root help's module list (finding 2).
- **Card 8 (glossary-hub-view)**
  - No test reads the glossary. Held.

**Findings**

1. **MEDIUM, design, card 5 (`cmd/lym#unboundedWaitFiles`).** Card 5 touches the `cmd/lym` package. Webster's batch gate runs tiers [0, 1] over the card scope, so it runs `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`. That test is tier1 and requires every production function to be reachable from a main package. Nothing reaches hubview's `Run`, `NewServer`, `ReadState`, `Live`, `WriteLauncher`, `Paths`, the panels or the layouts until card 7 mounts `viewcli.Command()`. The gate fails unless cards 5 to 7 land in one batch, and no card or overview decision promises that.
   - Fix: move the `unboundedWaitFiles` entry, and with it the PATTERN-daemon-wakeups bullet, into card 7. Or state that cards 3 to 7 share one batch.
   - Evidence: `cmd/lym/testonlycode_linux_test.go:1-2,85-86`; the gate batch line `[0, 1] card` in the rubric.
2. **LOW, consistency, card 7 (`cmd/lym#newRoot`).** Card 7 adds `viewcli.Command()` to `root.AddCommand` but never adds `view` to the root's "Available modules" list. The clitree check `strings.Contains(root.Long, child.Name())` passes only because "reviewed" in the root's Long already contains "view". The module list silently goes stale and no test catches it.
   - Fix: card 7 also adds `view` to the Available modules list in `newRoot`.
   - Evidence: `cmd/lym/main.go:217-218,230`; `cmd/lym/clitree_test.go:150-153`.
3. **LOW, design, card 2 (`internal/configreg#Modules`).** The config command's Long embeds every hub-wide module and every module name (`internal/configcli/configcli.go:625-659`). Its fixed text alone measures about 1530 bytes, and with both lists it lands near the 2000-byte `maxLongBytes` that `TestCLIForm_EveryCommand` enforces (`cmd/lym/clitree_test.go:169,280`). Registering `view` adds about 12 bytes, and the card states no headroom. This is unverified: the exact length needs a build.
   - Fix: card 2 states the measured Long length after `view` is added, or trims the text if it passes 2000.

**Tool calls**

- `cmd/lym/testonlycode_linux_test.go` header and `cmd/lym/tiertags_test.go` header: the manifest did not hold the test-only-code guard's tier and scope or the tier-tag rule.
- grep for tests reading `overview.md` and `glossary.md`: to find pinned doc invariants the manifest lacked. None found; the `overview.md` hits are plan fixtures.
- `internal/lymcwd/enforcement_test.go` and `configcli.go:620-660`: to check whether a list of packages that must not import lymcwd needs hubview (it does not), and to read the config help text that registering `view` grows.
- Byte count of the config help text's string literals: to estimate its headroom under the cap.

I created no throwaway repository.
