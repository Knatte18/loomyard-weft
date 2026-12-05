```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checked every bound, behaviour and fact claim the fix added or rewrote against the code at HEAD.

**[MEDIUM] Absent test-file patterns would widen the fixer cap for `none` and `python` plans**
- Changed text: the D2 rationale ("the landing's fixer cap reads the plan's row's patterns for a recipe with a plan…") and D5's fixer-cap sub-bullet, read with D2's Plan group, which says patterns are "absent for a language whose plans have none".
- Issue: today a plan language with no test-file matcher counts every path as a test file, so the fixer cap refuses everything. The fixed text says the cap reads the plan's row's patterns but never says what an absent pattern list means. Read literally, absent patterns match nothing, and the fixer cap would let through test files for `none` and `python` plans. That breaks D5's no-change claim and D1's bound that a row never removes a refusal.
- Evidence: `internal/planparser/reviewclass.go:103-108` (`IsTestFile` returns `true` when `testFileMatchers` has no entry for the language). `fixerTestFileMatcher` in `internal/loomcli/landingdeps.go` reads an unparsed plan as `none`, and its comment says "The none matcher counts every file a test file, so it over-covers."

**[LOW] `docgo.go` is not behind a Go plan kind today**
- Changed text: Scope ("the Go plan kind's `internal/loomshed/docgo.go`") and D6 ("A kind implementation keeps its literals … since its code is that kind's language alone").
- Issue: the doc-go-unlisted check runs on every plan and filters each ref by the `.go` suffix. No plan language or toolchain gate selects it. Calling it the Go plan kind's implementation states a fact the code does not hold. Moving it behind the go plan kind would change its result for a non-go plan that names `.go` files.
- Evidence: `internal/loomshed/docgo.go:28-40` and `:122-135` (`codeDir` checks `strings.HasSuffix(scope, ".go")`). A grep of `docgo.go` for `Language` or `GoToolchain` finds nothing.

**[LOW] `.fsproj` and `.vbproj` also live in the dependency kind's code**
- Changed text: D2 Files group, "`.fsproj` and `.vbproj` stay in the dotnet scope kind's code and join neither list".
- Issue: the sentence names only the scope kind. The same extensions are also literals in the farm hub's NuGet dependency reader. That is not false, but it is incomplete for a reader placing those literals for the D6 scan.
- Evidence: `internal/farmlisten/dependencies.go:55` `projectFileSuffixes = []string{".csproj", ".fsproj", ".vbproj"}`, alongside `internal/gatecli/dotnetscope.go:139`.

**Claims that hold:**
- farmserve names its Go and .NET cache directories by `lymdirs` constants (`internal/farmserve/golang.go:55`, `internal/farmserve/dotnet.go:54`).
- The shell guard loads no hub config; it reads only constants (`internal/shellguard/rows.go:704`).
- The shell-guard extension lists match `sourceFilePattern` (`rows.go:311`).
- The fixer-cap lists match `internal/landingshed/fixcap.go:23-26`.
- Only the go row has a narrowing source (`internal/gateslot/scoper.go:109`).
- `lym loom fmt` takes paths and no plan (`internal/loomcli/fmtverb.go`).
- The citation check accepts `.go` and `.cs` units and walks Go packages, skipping `testdata` (`internal/loomshed/citations.go:197,254`).
- The merge-record overlap is keyed on `.go` (`internal/landingshed/mergerecord.go:121,129`).

I created no throwaway repository.

Tool calls:
- A grep of language literals across non-test files under `internal/` and `cmd/`, plus the shell guard's config reads. My context lacked the tree-wide literal sites and the shell guard's imports.
- A read of `planparser.IsTestFile` and `planparser.IsAnyLanguageTestFile`. My context showed only their caller in `landingdeps.go`.
- A read of how `docgo.go`'s check is gated. My context held only its header and `codeDir`.
