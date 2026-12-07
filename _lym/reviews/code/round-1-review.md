---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/junit_integration_test.go#TestPytestJUnitContract
    summary: The vitest JUnit recordings have no contract test that drives real vitest and compares what lym reads with them, which PATTERN-test-stand-ins requires of every recording of an outside tool
    fix: "Add TestVitestJUnitContract to internal/gatecli/junit_integration_test.go beside TestPytestJUnitContract, at the same tiergate.Require(t, 1). Skip it when npx (Node) or vitest is not reachable, as the pytest test skips without python3 or pytest. Give it a vitest suite under internal/gatecli/testdata (a package.json naming vitest 5.1.2, a vitest config, and src/passing.test.ts, src/failing.test.ts and src/broken.test.ts matching the recorded runs), copied into a temp dir as copyPytestSuite does. For each vitest line of sources.txt, run its command with --outputFile.junit=<fresh file>, then compare through readJUnitResults the counts and failure node names of the fresh file with the recording's, and the exit code with the one sources.txt names. Never compare free text. Under -record-junit, write the fresh files over the recordings and rewrite only the vitest lines of sources.txt, keeping the other runners' lines, as the pytest recorder now does. Also add a recording, with its sources.txt line and a TestRunTierReadsTheJUnitFile row, of a --passWithNoTests run whose file argument matches no include glob. It pins that vitest writes a readable JUnit file with zero tests and exits 0, which D11's narrowed-share rule rests on. Without that file, junitCounter.readInvocation turns the share's exit 0 into 1. Unverified: that Node 20+ and vitest 5.1.2 are installed on this machine; the record says the parent arranges Node before this part's Weave row."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tiers_test.go#describe
    summary: No test pins that scopeInvocations marks only a narrowed share's invocations as share, so a whole vitest invocation that got --passWithNoTests by mistake would pass green with zero tests
    fix: "In describe (internal/gatecli/tiers_test.go:45), append \" share\" to an invocation's part when invocation.share is set, as it appends \" partial\". Then update each TestPlanTierRuns expectation whose invocation comes from a narrowed scope's modules (computed, base or card forms, built at internal/gatecli/tiers.go:336) to carry \" share\". Whole, explicit-target, guard and vet invocations stay without it. Unverified: which rows of TestPlanTierRuns' table build a narrowed scope; the fixer finds them by running the test after the describe change and reading which rows now differ."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/gateslot/config_test.go#TestLoadConfig
    summary: The diff removes TestLoadConfig rows that asserted the decoded Tier of a results trx, a results junit and a test_cache tier, and the trx no-{args} refusal, with no Loosened-Check trailer; the new declarations test checks only that a load succeeds
    fix: "Bring back in TestLoadConfig (internal/gateslot/config_test.go) the three loading rows the base held: results trx on a vstest tier with command \"dotnet test {args}\", results junit on a pytest tier with command \"python3 -m pytest {args}\", and test_cache true on a go-json tier with command \"go test {args}\". Each row's want is hubWith a Tier carrying Results \"trx\" or \"junit\" and Counter \"vstest\" or \"pytest\", or TestCache true, as at the base (git show 2fa83ff7ad:internal/gateslot/config_test.go, near lines 479-513). Use string literals for the values, since gateslot.ResultsTRX, ResultsJUnit and CounterPytest are gone. Then correct the Tests section of _lym/landing/summary.md, which says the removed rows were the ones the new test covers. Unverified: that each restored row fails once decodeTier stops copying Results or TestCache."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:127
    summary: The farm doc still says a farm tier must count with go-json, vstest or pytest and gives only pytest's one-invocation line, though a vitest tier now goes to the farm
    fix: "In internal/gatecli/farmdoc.go:127-129, name vitest beside pytest: the tier counts with go-json, vstest, pytest or vitest, and a pytest or vitest tier runs one invocation at most, its JUnit XML file coming back from the farm. The other option is to state the rule once through the counter kind's declared placement facts."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/languages.md:108
    summary: The Kinds table lists every concern with its kinds and registry, but has no row for the counter concern the diff adds
    fix: "Add a counter row to the Kinds table in docs/languages.md (after the farm dependencies row, line 117). Name the kinds and what each reads: go-json reads go test -json events; vstest reads VSTest's console summaries, or TRX files with results trx; pytest and vitest read the JUnit XML file their tier asks for with results junit. Give the registry as counterKinds in internal/gatecli/counterkinds.go. Say in the row that a tier, not a row, names the kind."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "Blast radius farm names less than the diff can break: it changes every local tier run's counter path and the load-time validation of every gate.tiers entry"
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to **Blast radius:** gate"
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/gateslot/tiers.go#checkTierCounter
    summary: "The refusal of results junit on a vstest tier names only results trx as the way forward, though vstest's declaration lets the tier set no results, which the base's refusal offered"
    fix: "In checkTierCounter (internal/gateslot/tiers.go), in the `format != declaration.Results` case, end the want with \", or no results\" when declaration.ResultsOptional is set. Change the expected text of the \"results junit on a vstest tier\" row of TestLoadConfig in internal/gateslot/config_test.go to match."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: PATTERN.md:6
    summary: "The PATTERN.md index line of PATTERN-language-table still reads code only behind a kind a row names, which its background now contradicts for counter kinds a tier names"
    fix: "In PATTERN.md:6, change \"code only behind a kind a row names\" to \"code only behind a declared kind, which a row names or, for a counter, a tier\". Keep the rest of the line."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1145
    summary: The gate overview says a tier is counted by its go-json or vstest counter, leaving out pytest and the vitest kind the diff adds
    fix: "In docs/overview.md:1145, change \"counted by its `go-json` or `vstest` counter\" to \"counted by its counter, of a counter kind `internal/langtable` declares\"."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopekind_test.go#TestStartInvocationResults_OpensTheArgsWithTheKindsWords
    summary: The new per-helper test's go-json, vstest and pytest rows repeat what TestRunTierReadsTheJUnitFile, TestFarmRunRequest and the existing runTier tests already pin
    fix: "Drop the rows AGoJSONTierAddsNothing, AVSTestTierWithNoResultsAddsNothing and APytestTierAsksForItsJUnitFile from TestStartInvocationResults_OpensTheArgsWithTheKindsWords in internal/gatecli/scopekind_test.go, and keep the two vitest rows. The pytest word stays pinned by TestRunTierReadsTheJUnitFile, whose command copies only on --junit-xml=*, and by TestFarmRunRequest's junit row. Unverified: that no other tier0 test fails once a go-json or vstest tier gets stray words, beyond the runTier tests the lens named."
---

### [BLOCKING] The vitest recordings have no contract test

**Location:** internal/gatecli/junit_integration_test.go#TestPytestJUnitContract

**Issue:** PATTERN-test-stand-ins requires a contract test for every stand-in of an outside thing. It drives the real thing and compares what lym reads from it with the recording, in the tier that needs the real thing. The decision record's constraint names the vitest JUnit files as such recordings. The diff adds three vitest recordings, but the only contract test is `TestPytestJUnitContract`, and the change description says outright that no vitest contract test exists. A listed constraint that is broken is BLOCKING. The code-correctness lens also could not settle whether vitest writes a JUnit file for a `--passWithNoTests` run that finds no test. D11's narrowed-share rule depends on that, and no recording pins it.

### [MEDIUM] The share marking of a narrowed invocation is unpinned

**Location:** internal/gatecli/tiers_test.go#describe

**Issue:** `scopeInvocations` sets `share: true` on each module invocation of a narrowed scope (`internal/gatecli/tiers.go:336`). `TestPlanTierRuns` compares runs through `describe`, which prints `partial` but never `share`. `TestStartInvocationResults` and `TestFarmRunRequest` take the flag as given. A whole vitest invocation marked as a share would get `--passWithNoTests` and pass with zero tests, and no test would fail.

### [MEDIUM] Removed decode assertions in TestLoadConfig

**Location:** internal/gateslot/config_test.go#TestLoadConfig

**Issue:** The base held rows asserting that a `results: trx`, a `results: junit` and a `test_cache: true` tier load into a Tier holding those values. It also held the `results trx` no-`{args}` refusal. The diff removes them. `TestLoadConfig_TierCounterRulesComeFromTheDeclarations` checks only whether `LoadConfig` returns an error, and no other test asserts the decoded `Results` or `TestCache` from a load. No commit carries a `Loosened-Check:` trailer, and the change description's claim that the new test covers the removed rows does not hold.

### [MEDIUM] farmdoc.go names the farm's counters without vitest

**Location:** internal/gatecli/farmdoc.go:127

**Issue:** The package doc still says a farm tier must count with `go-json`, `vstest` or `pytest`, and only pytest's one-invocation rule is stated. vitest's declaration lets its tier go to the farm, and the diff's own farm attempt test sends one there.

### [MEDIUM] docs/languages.md's Kinds table lacks the counter concern

**Location:** docs/languages.md:108

**Issue:** The table lists each concern's kinds and registry. The diff adds the counter concern and its `counterKinds` registry, and lists it in PATTERN-language-table's registry list, but not here.

### [LOW] The merge danger's blast radius is too narrow

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** Besides the farm protocol, the diff rewires every local tier run's counter and results handling (`invocationresults.go`, `tierrun.go`) and the validation of every `gate.tiers` entry (`checkTierCounter`). A defect there breaks local gate runs and config loads, not the farm alone. The `one-way` door holds: the protocol raise and the directory removals are not undone by a revert.

### [LOW] A vstest tier's junit refusal drops the no-results way forward

**Location:** internal/gateslot/tiers.go#checkTierCounter

**Issue:** For `results: junit` on a vstest tier, the refusal reads "want results trx". vstest's declaration sets `ResultsOptional`, so dropping `results` is a way forward too, and the base's refusal named it ("or no results").

### [LOW] The PATTERN.md index line contradicts its background

**Location:** PATTERN.md:6

**Issue:** The index says "code only behind a kind a row names". The background now says a counter kind is named by a hub's tier, not by a row.

### [LOW] docs/overview.md lists two counters

**Location:** docs/overview.md:1145

**Issue:** The gate overview lists only `go-json` and `vstest`. The line was stale before the diff, and the diff's fourth kind widens the gap.

### [LOW] The per-helper words test repeats covered rows

**Location:** internal/gatecli/scopekind_test.go#TestStartInvocationResults_OpensTheArgsWithTheKindsWords

**Issue:** Only its two vitest rows pin something no public-surface test holds. The go-json, vstest and pytest rows repeat coverage that `TestRunTierReadsTheJUnitFile`, `TestFarmRunRequest` and the existing runTier tests already hold.

## Rejected

- The code-correctness lens's open point, whether vitest writes a JUnit file for a `--passWithNoTests` run with no test, is no separate finding. F1's fix covers it with a recording.
- The code-scope lens found no unrequested scope and no unbuilt decision. I agree: the `ramroot.go` changes, the `countersdoc.go` move and the temp-prefix rename are forced by D3, D6 and D11 or by PATTERN-file-length.
- The hub's retired-root removal running on every farm attempt, not only the first, is no defect. `os.RemoveAll` on a missing path is a no-op, and the removal touches no directory the current fetch writes.
- The `vitest-load-error.xml` recording holds the recording machine's scratch path in its failure text. A recording keeps what the real tool wrote, and lym reads no path from that text.
