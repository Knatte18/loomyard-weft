```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, I looked for what calls, reads or asserts it.

**Per change, the set found and whether it is covered:**

- **Removed `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` and its file `farmdotnetumask_integration_linux_test.go`.**
  - Code, config and docs: a repo-wide grep (excluding `.lym`, `_lym`, `.git`, `.scratch` and `docs/research`) finds no reference left. Covered.
  - `docs/research/farm-build-store-timing.md:63` and `docs/research/dotnet-clr-crash-cause.md:63` still name the test. Both are measurement reports, which are exempt under prose's "measurement report" exception. Covered.
  - `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:230` names it too. Same exemption. Covered.
  - Its two `farmRig` fields: `serverUmask` (`farmrun_integration_linux_test.go:139-141`) is now set by the surviving test at `farmdotnet_integration_linux_test.go:279`, so it still has a user. `ownCaches` keeps its other users. Covered.
  - What the removed test asserted (verdict Passed 2, Failed 0 under umask 077) is still asserted, at least as tightly, at `farmdotnet_integration_linux_test.go` in the subtest `TheFarmGetsWhatItLacksOnceAndPassesBothTests`. This is no loosening, so no `Loosened-Check:` trailer is needed. Covered.
- **`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` now starts its server under umask 077.**
  - The file header at line 1 and the test's doc comment were both updated. They match the code (`rig.serverUmask = "077"`). Covered.
  - `PATTERN-test-speed` says a farm-rig test of `gatecli` names `finalize`. This test carries `//lym:only upkeep`, but the marker was there before the diff and is unchanged; the removed test carried the same. The diff does not cause this. Not a finding.
- **`TestGateTest_DotnetBuildStep` became the method `dotnetBuildSteps`, called from `TestGateTest_FailureAndObserverFlows`.**
  - No reference to the old name is left anywhere outside the research reports (grep). Covered.
  - The `scopes_integration_test.go` file header ("Each test is one flow over one hub… each starts from the seed with reset") still holds, because the steps go through `f.step`. Covered.
  - The flow's doc comment was updated to name the shared build. Covered.
  - `heavytree_test.go:16-28` gives a scopes hub `gateTreeUnits`. Unchanged and still accurate. Covered.
- **`requireDotnetTestPackages` now probes once per binary, through the new `probeDotnetTestPackages` and `dotnetProbe`.**
  - Callers: `dotnetfixture_integration_test.go:118` (reached from `TestGateTest_DotnetFixture` and `TestGateRedFirst_Dotnet`) and `farmdotnet_integration_linux_test.go:208`. All of them pass `exec.LookPath("dotnet")`, so the first caller's dotnet is the same program as every other caller's. Signature unchanged. Covered.
  - `internal/gatecli/dotnettestpackages/README.md` does not describe the probe. Covered.
  - `PATTERN-lym-files`: the temp dir is created through `lymtemp.MkdirTemp`, as the rule requires. Covered.
  - `PATTERN-test-only-code`: the new function and variable live in a `_test.go` file. Covered.
- **Package budget config.** No `gate.package_budget_exempt` entry for `internal/gatecli` exists in `_lym/config` (grep), so no config entry goes stale. Covered.
- **Rubric checks:**
  - Commit messages and departures: the range has no trailers and none is needed.
  - Declared PATTERN changes: none declared, and `PATTERN.md` is untouched.
  - Stencil wording: no stencil is touched.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. A grep across the whole repo, docs and config included, for the removed and renamed names, and for files naming the surviving tests. My context only had a `.go`/`.md`/`.yaml` grep.
2. A grep of `_lym/config` and `gateslot` for `package_budget`, to check whether a budget exemption entry exists for `gatecli`. My context had not read the config.
3. A grep of `dotnettestpackages/README.md` for probe, restore or umask wording. My context had only seen that the file exists.
