```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Per critical behaviour, the test that pins it**

1. **An assets file's target dependency ranges send their lowest version** (`internal/farmlisten/dependencies.go:196-204`, `minimumVersion` at `:280-294`). This is the bug fix. Pinned by `TestWorktreeDependencies/DotnetReadsLockAndAssetsFilesAndSkipsBinAndTestdata` (`internal/farmlisten/dependencies_test.go:36-44`, `:76-85`).
   - The row covers a bare version, a bounded range, a pinned range, an exclusive lower bound, a floating version and a project library's package dependency.
   - Every expected value is a literal, so the test is not tautological.
   - The base row's assertions are kept and none is loosened.
   - The diff extends the existing broad row and adds no narrow test.
2. **A target dependency that names a project is never sent as a NuGet package.** No test pins this.
   - The old path guarded it with `library.Type == "package"` (`dependencies.go:192`), and the base row pins that guard through `App.Lib/1.0.0` of type `project` (`dependencies_test.go:35`).
   - The new path has no such guard, and no row has a target dependency that names another project library.
   - A real assets file writes such a reference as a bare version, for example `"LymCsharp.Units": "1.0.0"` in lym-csharp's `dotnet/src/LymCsharp.Hydraulics/obj/project.assets.json`. I read this in the parent context.
   - When this breaks, a farm run is refused with `ErrPackagesLacking` (`internal/gatecli/farmattempt.go:344`). That is a critical break, so this is a finding.
3. **A lock-file project's assets dependencies are not sent when its restore never fetched them.** No test pins this. The finding on whether the code should hold that behaviour belongs to correctness, so there is no test finding here.

**Findings**

- **MEDIUM**, class `design`, location `internal/farmlisten/dependencies_test.go:44`.
  - Summary: the extended row has no target dependency that names a project library, such as `"App.Lib/1.0.0"` depending on another project `"Other.Lib": "1.0.0"` with `"Other.Lib/1.0.0"` of type `project` in `libraries`. So no test would catch a project reference being sent as a package, and the current code does send it.
  - Fix: in the same row, add such a dependency and a matching project library, keeping `want` unchanged for it. That makes the existing broad test pin that project names stay out.
  - Evidence: `dependencies_test.go:35`, `:44`; `dependencies.go:196-204`; lym-csharp `dotnet/src/LymCsharp.Hydraulics/obj/project.assets.json:6-9`.

Tool calls: none. I created no throwaway repositories.
