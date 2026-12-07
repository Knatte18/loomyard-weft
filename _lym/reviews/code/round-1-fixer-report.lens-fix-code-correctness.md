```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F2 and F3 changes and the F1 non-change for correctness (lens fix-code-correctness).

**Findings**

1. **BLOCKING (carried, not newly introduced).** The F1 premise is still open. `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, subtest `TheFarmGetsWhatItLacksOnceAndPassesBothTests`, still crashes the CLR in run 2 (`run 2 went to ""`, exit 134) in about half the runs.
   - The fixer's own runs show it. After the final F2 edit, 1 of 3 runs crashed. With the old flow put back (local run plus second restore), 3 of 6 crashed.
   - That supports the fixer's claim that the diff is not the cause. It does not make the test pass every run, which is the bar the review's `fix` sets (`-count=3` must pass all three).
   - The disposition has to be an explicit deferral to the parent, naming who decides. The test must not be reported as fixed.

2. **LOW.** The widened record check in `farmdotnet_integration_linux_test.go` (`record.Discovered != 2`, around line 309) was not red-checked on its own.
   - The fixer's red-check broke only `Command` and `RunDir` in `tierrun.go`, both at once. The failure output showed `Command:broken RunDir:broken`, so those two terms do fail.
   - `Discovered` is a separate `||` term, and nothing broke `counts.discovered`. The expected value 2 matches the observed `Discovered:2`, so the term is correct. Only its sensitivity is unproven.
   - The fixer should name this in the report, or break `counts.discovered` once.

**Checked, no defect**
- **Command literal.** `"dotnet test '"+farmDotnetTestProject+"'"` matches the observed record, `Command:dotnet test 'Library.Tests/Library.Tests.csproj'`.
- **RunDir.** `filepath.Join(rig.prime, farmDotnetDir)` matches the observed `.../warp-bare/dotnet`. The worktree is `rig.prime`, per `farmrun_integration_linux_test.go:1129`.
- **F3 row.** The restored row is identical to the base row, with indentation matching the surrounding rows. The red-check (`ResultsWhole: resultsWhole || true`) failed exactly that row with `noVerdict = ""`. After restoring, `TestFarmFlowsOnOneLiveFarm` passed 41 of 41, and `git diff` showed only the 8 added lines.
- **Net change.** The experimental `rig.gate(t, 0)` and the extra restore were reverted. The committed `farmdotnet_integration_linux_test.go` diff is only the F2 lines.

**Tool calls:** none. My context already held everything this lens needed.

**Throwaway repositories:** none created.
