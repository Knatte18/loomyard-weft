---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/farmserve/provision.go:391
    summary: The Hello's Go version list still branches on the language literal farmwire.LanguageGo on a line the diff rewrote, which PATTERN-code-conventions forbids
    fix: "In `(*machine).state` in internal/farmserve/provision.go, replace `if lang.name == farmwire.LanguageGo {` with `if lang.farm.Toolchain == langtable.ToolchainGoEnv {`, and add `github.com/Knatte18/loomyard/internal/langtable` to that file's imports. The `language` struct (internal/farmserve/language.go) already holds `farm langtable.Farm`, so the field is visible in package farmserve. With the shipped table, only the `go` row has the go-env toolchain kind, so the Hello's GoVersions list stays the same."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farmroute.go#farmTable
    summary: farmTable reads the package-level langtable.Shipped() for a config with no scoper, so a gate decision site reads a package-level table, which PATTERN-language-table forbids
    fix: "Make `farmTable` in internal/gatecli/farmroute.go return `cfg.Languages` alone, dropping the `cfg.Scoper == \"\"` branch. Alternatively, delete `farmTable` and pass `cfg.Languages` at its call sites in farm.go, farmattempt.go, farmchoice.go and farmroute.go. `gateslot.Load` always sets `Languages` and refuses an unknown scoper (internal/gateslot/config.go:341,467), so a loaded config keeps today's behaviour. In internal/gatecli/farmroute_test.go `TestFailOnCarriedToolSkips`, build `goHub` as `gateslot.Config{Scoper: \"go\", Languages: langtable.Shipped()}`, and build `goHubWithDotnet` with the same two fields plus its `Farm.Toolchains`, so each still lists the go program. Unverified: that no other test hands a scoperless config to `farmPrograms`, `runFarmListen`, `farmDependencies` or `runFarm`. A search of internal/gatecli found only `TestFailOnCarriedToolSkips`, and farmchoice_test.go:330 already sets both fields."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/langtable/langtable.go#parseFarm
    summary: An empty version_pattern is refused with the false cause that it does not compile, and the message prints <nil>
    fix: "In `parseFarm`, check `spelled.VersionPattern == \"\"` before calling `regexp.Compile`, and return `fmt.Errorf(\"its farm version_pattern is empty; want a regular expression of a toolchain version\")`. Keep the existing `does not compile (%v)` message for a non-nil compile error alone."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/farmserve/language_test.go#TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock
    summary: The test builds its expected list with the same rule as Row.ownsFarm, so it can only confirm a copy of the code under test
    fix: "In `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock`, replace the loop that builds `want` from `row.Farm != nil && row.Gate.FarmLanguage == row.Name` with `want := langtable.Shipped().FarmLanguages()`, converted to `[]farmwire.Language`. Its literal `[go dotnet]` is pinned by langtable's `TestShipped_FarmBlocksOfEachFarmLanguage`. Keep the per-language block comparison and the `none` check. Unverified: that the test still fails once `farmLanguages` is broken; check this by dropping a row in `farmLanguages`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmroute_test.go#TestFarmBar_ARowWithNoFarmLanguageStaysLocal
    summary: A narrow test of one farmBar reason sits beside TestFarmBar, the table test that holds every other farmBar reason as a row
    fix: "Fold `TestFarmBar_ARowWithNoFarmLanguageStaysLocal` into `TestFarmBar` in the same file. Let a row carry its own `gateslot.Config`, or a scoper and a parsed table. Add one row whose config names the parsed `extra` row with the farm enabled, and whose want is the reason `the extra scoper names no farm language, so its tier runs stay on this machine`. Then delete the standalone test. The parsed table can be built once, before the table, with the same YAML."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/dependencies.go#receiveDependencies
    summary: For a language of the none dependency kind, whose cache is the empty path, receiveDependencies fails in os.MkdirAll with a mkdir error instead of refusing the stream by name
    fix: "In `receiveDependencies`, right after the `languageOf` lookup, return `fmt.Errorf(\"%q keeps no dependency cache, so it takes no dependency stream\", name)` when `lang.dependencyCache(\"\")` is empty, the none kind's `cache` answer. A name-based check also works: test `lang.farm.Dependencies == langtable.DependenciesNone`, importing langtable."
---

The diff does what the decision record asks:
- Rows own or name a farm block, and the parser refuses a reference to a row that owns no block.
- Each farm package has one registry per kind concern.
- The server runs exactly its own build's rows that own a block.
- The route keeps a no-farm row local.
- The docs and the PATTERN background are updated.

I traced the Go and .NET behaviour against the removed code:
- Version patterns, program paths, cache directory names and order, prebuild, system packages and GOFLAGS all match.
- The run-settings set is the same. Only the order changes, as the change description says, and no name repeats in `FinalEnv.Set`.

Two rule violations block the change. Both are in code the diff wrote or rewrote.

### [BLOCKING] The Hello's Go version list branches on a language literal

**Location:** internal/farmserve/provision.go:391

**Issue:** `(*machine).state` keeps `if lang.name == farmwire.LanguageGo`, on a line the diff rewrote from `name == farmwire.LanguageGo`. PATTERN-code-conventions forbids branching on a language literal outside the table. It also says a change that touches such a literal moves it into the table rather than keeping it. The toolchain kind already says what the branch means: the versions of the go-env toolchain are the Go versions.

### [BLOCKING] farmTable reads the package-level shipped table

**Location:** internal/gatecli/farmroute.go#farmTable

**Issue:** For a config with no scoper, `farmTable` returns `langtable.Shipped()`. PATTERN-language-table says a consumer that loads the hub's gate config reads its row through that config, and that no decision site reads a package-level table. The diff's one new exemption covers the farm server, not the gate route. A loaded config always carries `Languages` and a valid scoper, so only configs built in tests reach the fallback. Those tests can hand in a table themselves.

### [LOW] An empty version_pattern is refused with a false cause

**Location:** internal/langtable/langtable.go#parseFarm

**Issue:** An empty pattern compiles, so `err` is nil. The refusal still reads `version_pattern "" does not compile (<nil>)`.

### [LOW] TestServedLanguages derives its expected list with the code's own rule

**Location:** internal/farmserve/language_test.go#TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock

**Issue:** `want` is built with `row.Farm != nil && row.Gate.FarmLanguage == row.Name`, which is the same formula as `Row.ownsFarm`. The expected value then comes from the code under test rather than from an independent source.

### [LOW] The extra-row farm route test is a narrow test beside the TestFarmBar table

**Location:** internal/gatecli/farmroute_test.go#TestFarmBar_ARowWithNoFarmLanguageStaysLocal

**Issue:** `TestFarmBar` holds every other `farmBar` reason as a row. This test pins one more reason in a test of its own. As a `TestFarmBar` row it would still meet the acceptance criterion.

### [NIT] A none-kind dependency stream fails in mkdir instead of being refused

**Location:** internal/farmserve/dependencies.go#receiveDependencies

**Issue:** The none kind's cache is `""`, so `os.MkdirAll("")` fails before the dependency-file check runs. No shipped row reaches this path today. The planned Python farm work builds on the none kind.

## Rejected

- Aliasing of the block's `GoFlags` slice by the runner's `append`: yaml.v3 decodes a slice with cap equal to len, so the append reallocates, and the base aliased its package variable the same way.
- Merge danger: `two-way` holds. The wire gains no field, the table is embedded in each binary, and no hub config key's meaning changes. `farm` names the blast radius, since the gate's farm route is the farm's own route.
- Loosened check in `TestHeldFiles`, which dropped the `AnUnknownLanguage` row: farmserve's `TestMissingDependencies` row `EveryDependencyOfALanguageTheFarmDoesNotRunIsMissing` still holds that behaviour.
