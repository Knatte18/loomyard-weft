```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, name the test that pins it, and flag any narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it:**

- **A non-crashed farm attempt must pass on the farm.** Pinned by `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/TheFarmGetsWhatItLacksOnceAndPassesBothTests` (`internal/gatecli/farmdotnet_integration_linux_test.go:329-341`) and by `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (`internal/gatecli/farmdotnetumask_integration_linux_test.go:28-33`).
  - `farmRunOf` returns the attempt as the verdict (`farmdotnet_integration_linux_test.go:186-188`).
  - It fails the test when the call holds no record with `Host == r.machine` (`:180-184`).
- **The dependencies a run sent are read from the farm attempt.** Pinned by the same packages subtest, `:333-335`.
- **The crash branch of `farmRunOf`: log a crash and take the verdict from the rerun** (`:189-195`). No test pins it, and that is no finding.
  - The decision record's "No test seam" entry says only a .NET runtime crash reaches this path, and no test can force one.
  - The branch is test-helper code. If it broke, it would fail or pass an integration test; it would land no wrong production code, lose no data and corrupt no record.
  - The rubric exempts a missing test for a single branch.
- **The gate writes the crash rerun's record with the call's `CallID` and `Rerun` set.** This is existing production behaviour the helper relies on (`internal/gatecli/farmroute.go:430,742`; `internal/gatecli/run.go:857`). The diff does not change it, so it is out of this lens.

**Narrow tests:** none. The diff adds no test function. `farmRunOf` is one shared helper that both existing tests call, so no separate narrow test exists to merge.

**Findings:** none.

**Tool calls:** none. My context already held everything this lens needed.

**Throwaway repositories created:** none.
