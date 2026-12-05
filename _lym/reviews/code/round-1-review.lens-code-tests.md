```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff moves or adds, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it**
- **Each row's gate facts (scope, own/card as diff, test unit, red-first, shared build, build cache, extras, narrowing) match the old scoper rows.** Pinned by `TestShipped_RowsKeepTheGateFactsOfEachLanguage` (`internal/langtable/langtable_test.go:403`).
- **Parser refusals: unknown key, duplicate row, undeclared kind, shared source extension, malformed extension, and a command, counter or results key.** Pinned by `TestParse_RefusesAMalformedTable` (`langtable_test.go:480`).
- **Every declared kind has a registry entry.**
  - Scope and red-first: `TestKindRegistries_CoverEveryDeclaredKind` (`internal/gatecli/scopekind_test.go:651`).
  - Extras: inside `TestConfig_LanguageRowReads` (`internal/gateslot/config_test.go:100-107`).
  - Build cache: `TestTrims_CoverEveryBuildCacheKind` (`internal/buildcache/gotrim_test.go:283`).
- **An extra row with `whole`/`none` kinds runs whole and leaves red-first unjudged.** Pinned by `TestLanguageRow_AnExtraRowRunsAsItSays` (`scopekind_test.go:669`).
- **The fixer cap's refusal set is unchanged.** Pinned by `TestFixCap_Exceeded` (`internal/landingshed/fixcap_test.go:39-47`: go.work, Makefile, .csproj, .sln, .props, Directory.Build.props, gate.yaml) and by `TestShipped_FilesFactsFeedTheSitesThatReadEveryRow` (exact lists, so `.fsproj` and `.vbproj` stay out).
- **The shell guard's extension set is unchanged.** Pinned by the settings golden (`internal/shuttleengine/claudeengine/testdata/settings-golden.json`) and by `TestShipped_FilesFactsFeedTheSitesThatReadEveryRow`.
- **`NarrowingTrusted` is true only for go.** Pinned by `TestConfig_NarrowingTrusted` (`config_test.go:191`; go, none and dotnet cases) and by python's nil narrowing in `TestShipped_RowsKeepTheGateFactsOfEachLanguage`.
- **Merge-record package overlap counts `.go` directories.** Pinned by `TestComputeOverlap` (`internal/landingshed/mergerecord_test.go`).
- **Build cache trim per row.** Pinned by `TestTrim` (`internal/buildcache/buildcache_integration_test.go`).
- **The farm language of each row** (go→go, none→go, dotnet→dotnet, python→none, so python runs stay local). Pinned for go and dotnet only, by `TestFarmDependencies` and `TestFailOnCarriedToolSkips`. **Nothing pins none→go or python→local any more.**

**Findings**

1. **MEDIUM, consistency.**
   - Location: `internal/gateslot/config_test.go:96-148` (`TestScoperRows` became `TestConfig_LanguageRowReads`) and `internal/gatecli/farmroute.go:136-147`.
   - Summary: the old test asserted `FarmLanguage` for each row. Those assertions were removed with no `Loosened-Check:` trailer, and no test now pins the `farmLanguages` map's none→go entry or python's missing entry (python runs must stay local).
   - Evidence: at the base, `git grep FarmLanguage 4c73905ac -- '*_test.go'` finds config_test.go:162-166. On HEAD, grep finds no `farmLanguage` in any `_test.go`, and farm tests only build configs with `Scoper: "go"` or `"dotnet"` (`farmchoice_test.go:329`, `farmroute_test.go:223`).
   - Fix: add one table test of `farmLanguage` over go, none, dotnet, python and "" with literal expectations.

2. **NIT, design (test economy).**
   - Location: `internal/gateslot/config_test.go:108-129`.
   - Summary: the go, none and dotnet rows of `TestConfig_LanguageRowReads` assert red-first kinds that `TestShipped_RowsKeepTheGateFactsOfEachLanguage` (`langtable_test.go:403`) already pins per row. The config-side test only needs to show that `RedFirstMode` and `GoExtras` read the named row: one real row plus `no-such-row` would do.

Tool calls:
1. Read `config_test.go:185-215`, the fixcap_test refusal rows, the shellguard test files, the farm tests and the mergerecord_test paths. I needed to confirm which existing tests pin the moved behaviours, and that context only held the diff hunks.
2. Grepped the gatecli farm tests for scoper and python cases, and read the `farmBar` "no farm language" branch. I needed to check whether any test pins the per-row farm language; context lacked the farm test bodies.

I created no throwaway repositories.
