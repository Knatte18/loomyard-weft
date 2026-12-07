```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour in the diff, find the test that pins it, and flag narrow tests that a broad test could hold.

**Per critical behaviour, the test that pins it**

1. **Tier validation reads the declarations** (counter, results, test_cache; a wrong pairing is refused).
   - Pinned by `TestLoadConfig_TierCounterRulesComeFromTheDeclarations` (internal/gateslot/config_test.go:313).
2. **A vitest run with no readable JUnit file fails** (exit 0 becomes 1, so no false green).
   - Pinned by `TestRunTierReadsTheJUnitFile/AVitestRunThatWritesNoFileFailsNamingIt` (tierrun_test diff, part3 L39).
3. **A failed vitest test, or a file that fails to load, reads red.**
   - Pinned by the `TestRunTierReadsTheJUnitFile` rows `AVitestFailedTest…` and `AVitestFileThatFailsToLoad…` (part3 L28–37).
4. **The farm takes the results format by name: it sets `LYM_JUNIT_FILE` and returns the file.**
   - Pinned by `TestRunnerMode` (runner_integration_linux_test.go:226).
   - Also pinned by the farm attempt rows for vitest and pytest (farmattempt_integration_linux_test diff, part1 L586–618), and by `runResultsLease` (farmlisten socket test).
5. **The wire field rename and the `ProtocolVersion` raise.**
   - Pinned by `TestDecodePairing`'s field list (farmwire/pairing_test.go:199).
6. **Placement bars match the old VSTest and JUnit bars.**
   - Pinned by `TestRunBar` rows (farmcore/placement_test.go) and `TestFarmBar` (farmroute_test.go:85–93).
7. **`--passWithNoTests` goes on a share only, never on a whole invocation.**
   - At the word level, pinned by `TestStartInvocationResults_OpensTheArgsWithTheKindsWords` (scopekind_test diff, part2 L698) and `TestFarmRunRequest`'s vitest share row (farmattempt_test diff, part1 L643).
   - Where the flag is set, in `scopeInvocations`, nothing pins it (finding 1).
8. **The gate refuses a call's own `--outputFile` words.**
   - Pinned by `TestResultsArgsRefusal`'s vitest rows (trx_test diff, part3 L249–252).
9. **uv-lock's settings set `UV_FIND_LINKS` at `deps/uv-lock`.**
   - Pinned by `TestRunSettings` (farmserve language_test diff, part1 004 L101).
   - Also pinned by `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` (farmpython_integration_linux_test diff, part1 L707–713).
10. **The hub removes its retired `wheels` fetch root before it fetches.**
    - Pinned by `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` (part1 L686–703).
11. **The held-parts trim keeps its order and size accounting.**
    - Pinned by `TestTrimRemovesEveryKindOfItem`, `TestCacheItemsOfPythonMarkersSharingAWheelGiveItToTheMarkerUsedLast` and `TestCacheItemsOfEachLanguage` (trim_test diff).
12. **`linkSharedCaches` makes the link's parent for the nested `deps/uv-lock` name.**
    - Pinned by `TestTrimLeavesTheCachesBehindSharedCacheLinks`: its IsLink loop over `languageCacheDirNames` (trim_test.go:154, 167–171).
13. **`counterKinds` covers every declared kind.**
    - Pinned by `TestKindRegistries_CoverEveryDeclaredKind` (scopekind_test diff, part2 L684).
14. **The start-up sweep keeps `deps` and removes `pythonwheels`.**
    - No test calls `sweep` or `prepareRAMRoot`.
    - Losing this costs only a cache, which is sent again, so it is not critical and there is no finding.

**Findings**

1. **MEDIUM, design.** Location: internal/gatecli/tiers.go:336 (`scopeInvocations`, the share marking).
   - Summary: no test pins that only invocations of a narrowed share are marked `share`, while whole, explicit-target and red-first invocations are not.
   - A break that marks a whole vitest invocation as a share gives it `--passWithNoTests`. A whole run whose globs match nothing would then pass green with zero tests, which lands wrong code.
   - Evidence: `TestPlanTierRuns` renders each run to a string for comparison (tiers_test.go:546). The diff changed none of its expectations to carry `share` (part3 L123–135). `TestStartInvocationResults` hands `share` in by hand (scopekind_test diff, part2 L703–728).
   - Fix: give `TestPlanTierRuns` a vitest computed-scope row and a whole-scope row whose expected invocations, or rendered commands, show `share` true only on the narrowed one.

2. **LOW, design.** Location: internal/gatecli/scopekind_test.go (`TestStartInvocationResults_OpensTheArgsWithTheKindsWords`).
   - Summary: this narrow per-helper test duplicates coverage that the public-surface tests already hold.
   - Its pytest row's `--junit-xml=` word is covered by `TestRunTierReadsTheJUnitFile`, whose command copies only on `--junit-xml=*`, and by `TestFarmRunRequest`'s pytest row. Its go-json and vstest rows ("adds nothing") are held by every existing `runTier` test of those counters.
   - Only the vitest whole and share rows add coverage. They could be rows of `TestRunTierReadsTheJUnitFile`, with an invocation `share` field and a command that records whether `--passWithNoTests` arrived.
   - Evidence: scopekind_test diff (part2 L698–735), tierrun_test diff (part3 L49–53), farmattempt_test diff (part1 L626–634).

I created no throwaway repositories.

Tool calls:
1. Grep of farmserve and farmwire tests for sweep, link and results-format use: to find which tests reach the RAM-root sweep and the shared links.
2. Read of trim_test.go 135–175 and a search for `sweep` callers: to confirm the shared-link test exercises the nested link parent.
3. Grep of `TestPlanTierRuns` for invocation and share: to see whether the plan test asserts the share flag.
4. Grep of the start of `TestPlanTierRuns`: to see the shape of its expected invocations.
5. Grep for how `TestPlanTierRuns` renders runs for comparison: it renders strings (L546), so `share` is not compared.
