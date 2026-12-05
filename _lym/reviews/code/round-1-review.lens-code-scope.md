```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the board entry.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the two points under the Goal's `## Idea`:
- **G1:** make the farm's dotnet home hold what `dotnet` needs to create its shared-memory folders, so the test runs on the farm.
- **G2:** a skip covers only a missing program; a program that runs and errors fails the test.

**Per change:**
- **C1** traces to **G1**. It adds `dotnetSharedMemoryDir` and `homeDirs` in `internal/farmserve/dotnet.go`, the `homeDirs` method and `languageHomeDirs` in `internal/farmserve/language.go`, and the loop in `makeWorkDirs` in `internal/farmserve/ramroot.go`, which serves both a new and an emptied run directory.
- **C2** is forced by C1. `goEnvToolchain.homeDirs` in `internal/farmserve/golang.go` returns nil, and it exists only because C1 added a method to the interface.
- **C3** is forced by C1. The `internal/farmserve/doc.go` paragraph adds the new duty to the package doc's description of the toolchain kind, which C1 would otherwise leave incomplete.
- **C4** is forced by C1. `internal/farmserve/ramroot_test.go` is the test of G1's new behaviour.
- **C5** is forced by C1. The `checkCleanedUp` and `checkHomeHoldsOnlyToolchainDirs` changes in `internal/farmserve/runsession_integration_linux_test.go` follow from C1: an emptied run's home is no longer empty, so the old cleaned-up check would fail (commit be5495ffd).
- **C6** traces to **G2**. In `requireDotnetTestPackages` in `internal/gatecli/dotnetfixture_integration_test.go`, the three `t.Skipf` calls become `t.Fatalf`. The doc comments of `TestGateTest_DotnetFixture`, `writeDotnetFixture` and `dotnetFixtureFiles` change to match.
- **C7** is forced by C6. The doc comment of `TestGateRedFirst_Dotnet` in `internal/gatecli/redfirstdotnet_integration_test.go` now states the new skip rule.

**Per decision:**
- **G1** is built by C1, with C2–C5 forced by it.
- **G2** is built only in part, by C6 with C7 forced by it. The finding below covers the part the diff leaves out.

No change traces to nothing, so the diff adds no unrequested scope.

**Findings**

1. **MEDIUM, class `scope`, at `cmd/lym/csharpfixtures_integration_test.go:125`.** G2 is not built everywhere it applies. `dotnetTargetFramework` still calls `t.Skipf("dotnet --version failed, so no .NET SDK is installed: ...")`, so in `TestCSharpFixtures_CompileWithDotnet` a `dotnet` that is on PATH but errors still skips instead of failing.
   - **Evidence:** `cmd/lym/csharpfixtures_integration_test.go:59-62` already skips when `dotnet` is not on PATH. Line 125 then skips a second time when the program runs and errors, and the doc comment at line 120 states that behaviour. The Goal's `## Idea` states the rule without limiting it to the gate package's tests.
   - **Fix:** change that `t.Skipf` to `t.Fatalf` and update the doc comment at line 120 to match, as C6 did for `requireDotnetTestPackages`.

**Tool calls**
- `sed`/`grep` on `internal/gatecli/dotnetfixture_integration_test.go:176-200`, `internal/gatecli/farmdotnet_integration_linux_test.go:235-255`, and a search for .NET skips across `internal` and `cmd`. I needed to check whether G2 was built everywhere: the diff pieces held only the changed hunks, and the manifest had no search for other .NET skips.
- `sed`/`grep` on `cmd/lym/csharpfixtures_integration_test.go`. The skip at line 125 that the search found was outside the diff and the manifest.

I created no throwaway repository.
