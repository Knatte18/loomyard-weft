```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I name the test row that pins it.

**Per behaviour, the test that pins it**

1. **A package whose tests all belong to one cached covered tier runs under that tier's command and cache flag.** Pinned by `TestRunInvocationsCoveredTierShares`, row "a package with tests of a cached covered tier alone…". Its expected output is `zero ./b -skip=^tier0$` (`internal/gatecli/testtargets_test.go:81`).
2. **A package that holds tests of the covered tier and of the run's own tier stays with the covering command, so no test is lost or run twice.** Pinned by the same row: package `c` lands in `narrowed ./a ./c -count=1`, and `./b` appears exactly once (`testtargets_test.go:81`).
3. **The covering command's `{targets}` stays whole.** Pinned by the same row: `whole ./a ./b ./c` (`testtargets_test.go:81`).
4. **A covered tier without `test_cache` splits nothing.** Pinned by row "a covered tier without test_cache…" (`testtargets_test.go:84-88`).
5. **A call that must start its tests (`runsLive`) splits nothing.** Pinned by row "a call whose runs must start their tests…" (`testtargets_test.go:89-95`).
6. **When every package goes to covered shares, the covering command is skipped and the stderr line says so.** Pinned by row "a covered tier that takes every package…" (`testtargets_test.go:96-102`).
7. **When no package holds a test of the tier, nothing runs and the old line prints.** Pinned by `TestRunInvocationsTestTargets` (`testtargets_test.go:100-110`).
8. **`numberedTierEnv` and `mustStartTests` give the run's own env the cache-off flag for a manual tier or a `runsLive` call, and the tier's key flag otherwise.** Pinned by the `tierCommandEnv` rows in `internal/gatecli/farmattempt_test.go:82-84`, and by the integration subtest at `internal/gatecli/test_integration_test.go:1287`.
9. **`cachedCoveredTiers` turns a split off when the covering tier itself must start its tests (`NoCarry`, manual, billed).** No row. The only `mustStartTests` row is the call-level `runsLive` row in item 5.
10. **`cachedCoveredTiers` leaves out a covered tier that is `carry: false`, manual or billed, or has a different counter, or a command with no target placeholder.** No row. The env half of the no-carry case is still safe: `TierEnv` gives `NoCarry` the cache-off flag (`internal/gateslot/pool.go:523`), and item 8 covers `numberedTierEnv`.
11. **A package with a test that has no `tiergate.Require` stays with the covering command.** No row. `writeTierModule` and the mixed package hold only `Require` tests (`testtargets_test.go:33`, `:55-56`).
12. **A target that names no directory, such as an import path or pattern, stays in the covering command's targets.** No row in the split test.
13. **`planTierRuns` fills `coveredTiers` from `cfg.Tier(covered)`.** No row. The split test builds `tierRun.coveredTiers` by hand (`testtargets_test.go:112-117`). `internal/gatecli/tiers_test.go` never reads `coveredTiers`, and nothing compares whole runs: the one `reflect.DeepEqual` at `:694` is in `skippedInside`. If the wiring dropped, the feature would turn off and no test would fail.
14. **The refactor of `runCommandStep`: TRX results, memory-cap refusal, shell-start refusal, stop at the first failing step.** For a single step these are pinned by tests that already exist and still drive `runInvocations`/`runTier`:
    - TRX: `internal/gatecli/tierrun_spawn_test.go:220`
    - memory cap: `internal/gatecli/tierrun_memorycap_linux_test.go:40-47`
    - shell start: `internal/gatecli/farmattempt_integration_linux_test.go:354`

    With several steps, a failing covered step stopping the covering command has no row.

**Findings**

- None raised. Under the rubric's "Test economy", items 9–13 and the multi-step early return each have no row, but each is a single case or branch. If one broke, the gate would lose its cache saving or rerun tests uncached; it would not land wrong code, lose data or corrupt a record. So none is a finding.
- Item 2, the one break that would lose tests (a package holding a test of the run's own tier sent to the covered share), is pinned.
- No redundant or tautological test: the expected outputs are literals (`testtargets_test.go:67`, `:81`, `:100-101`).
- Outside this lens, for the handler: `TestRunInvocationsCoveredTierShares` calls `tiergate.Require(t, 0)` but spawns shells and `go list` through `runInvocations` (`testtargets_test.go:48`, `:120`). That bears on PATTERN-test-speed's "tier0 spawns nothing".

**Tool calls**

1. grep of the gatecli tests for the split and cache-env symbols: to find tests outside my context that pin the split and env.
2. grep of `test_integration_test.go` and the plan tests for covers: to check whether any planning test pins the `coveredTiers` wiring.
3. grep of `tiers_test.go` for `coveredTiers` and whole-run comparisons: to rule out a DeepEqual over `tierRun` that would pin it.
4. sed of `tiers_test.go:670-700`: to confirm what that one DeepEqual compares.
5. grep for tests that drive `runInvocations`/`runTier`, the TRX path, the memory cap and the shell-start refusal: to find the tests that pin the refactored step paths.

I created no throwaway repository.
