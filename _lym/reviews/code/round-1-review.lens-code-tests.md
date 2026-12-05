```yaml
lens: code-tests
outcome: reported
```

The code-tests lens checks, for each critical behaviour the diff adds, which test would fail if it broke. Every critical behaviour has one; I raise two LOW findings and no MEDIUM or BLOCKING one.

**Per critical behaviour, the test that pins it**

- **The server runs exactly the shipped rows that own a farm block:** `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock` (farmserve), and `TestShipped_FarmBlocksOfEachFarmLanguage` (langtable), which pins the literal `["go","dotnet"]`, `none` naming go's block and python having none.
- **The parser refuses a farm reference to a row without a block, a row with both, bad kinds, programs, patterns, paths and placeholders:** `TestParse_RefusesAMalformedTable`, its new rows.
- **A forward `farm_from` resolves, and the placeholders fill in:** `TestParse_AFarmReferenceTakesTheOwnersBlock`.
- **Every declared kind has a registry entry:** `TestLayoutOf_CoversEveryDependencyKind` (farmwire) and `TestKindRegistries_CoverEveryDeclaredKind` (farmlisten and farmserve).
- **A row with no farm language stays local with the existing reason:** `TestFarmBar_ARowWithNoFarmLanguageStaysLocal`.
- **Each dependency kind keeps its held-file layout, and markers install last:** `TestHeldFiles` and `TestIsDependencyFile` (farmwire), `TestReceiveDependencies` and `TestMissingDependencies` (farmserve).
- **The Go run environment that moved into the YAML:** `TestRunnerMode` (farmserve, tier1) pins every entry exactly: GOENV, GOCACHE, GOMODCACHE, GOPROXY, GOSUMDB, GOTOOLCHAIN, GOTELEMETRY, `GOFLAGS … -mod=readonly`, with GOTMPDIR unset. `TestRunSettings` covers the same at tier0.
- **.NET's symlink-resolved `DOTNET_ROOT`:** the two `DotnetRoot…` rows of `TestRunSettings`.
- **Version patterns and program paths from the block:** `TestFindToolchain` and `TestStoreToolchainKeepsADistributionOnlyWithItsProgram`. The `ValidGoVersion` seam keeps its existing test.
- **System packages from the block:** `TestProvisionPackages`, plus the apt integration test.
- **Cache directory names and cache walks per kind:** `TestCacheItemsOfEachLanguage` and the trim test's `languageCacheDirNames` loop (`trim_test.go:161`).
- **The hub reads its table for the toolchain filter, dependency reader and archive:** `TestWriteToolchainRoot`, `TestWorktreeDependencies` and `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree`.
- **A config with no scoper falls back to the shipped table:** `TestFailOnCarriedToolSkips`, whose `goHub` is `Config{}`, through `farmPrograms`.
- **.NET's other fixed run settings, now in the YAML:** none pins them (NUGET_HTTP_CACHE_PATH, NUGET_PLUGINS_CACHE_PATH, the telemetry and first-run switches). This is single keys, not a critical break, so it is no finding.
- **The prebuild refusal for a language that does not prebuild:** no test. A wrong value only refuses or fails a run, so it is no finding.

**Findings**

1. **LOW, consistency.** `internal/farmserve/language_test.go`, `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock`.
   - The expected list is built with `row.Farm != nil &amp;&amp; row.Gate.FarmLanguage == row.Name`, which is the same formula as `Row.ownsFarm` (`internal/langtable/langtable.go`, diff 007 lines 186-189).
   - So it checks the server against a copy of the parser's rule, not an independent value.
   - Fix: take the expected list from a literal, as `TestShipped_FarmBlocksOfEachFarmLanguage` does with `["go","dotnet"]`, or assert `servedLanguages()` names equal `langtable.Shipped().FarmLanguages()` and leave that list to langtable's literal pin.
   - Evidence: diff 004, lines 31-55.
2. **LOW, consistency.** `internal/gatecli/farmroute_test.go`, `TestFarmBar_ARowWithNoFarmLanguageStaysLocal`.
   - It is a narrow test of one `farmBar` reason.
   - The broad table test `TestFarmBar`, in the same file, holds every other `farmBar` reason as a row.
   - Fix: make it a row of `TestFarmBar`, adding a config (scoper and parsed table) field to the row struct.
   - Evidence: diff 006 lines 263-284; `TestFarmBar` row struct at `farmroute_test.go:54-80`.

Tool calls:
1. A grep of the test files for the run-environment keys, `-mod=readonly`, `farmPrograms`, the prebuild refusal and `.fsproj`, plus `TestRunSettings` and `TestFarmBar`: my context did not show which tests pin the data that moved into the YAML.
2. `runner_integration_linux_test.go` lines 225-262 and the farmmodules test: needed to confirm `TestRunnerMode` pins the full Go environment.

I created no throwaway repositories.
