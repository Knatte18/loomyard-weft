```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decision record's goal points and its `Added after Discussion` entry (code-scope lens).

**Per change**
- **C1:** `dotnetFarmRig.gate` now returns every record of the call, grouped by the latest record's `CallID` (`farmdotnet_integration_linux_test.go:165-168`, `:234-246`). It traces to A1, "assert on the farm attempt's record by CallID", and serves G2.
- **C2:** the new `farmRunOf` helper (`farmdotnet_integration_linux_test.go:171-196`) traces to A1 on three counts:
  - It picks the farm attempt by `Host` within the call.
  - It logs a runner crash with `t.Logf` and takes the rerun's record as the verdict.
  - It returns the attempt itself as the verdict when the attempt did not crash, so a non-crashed attempt must still pass on the farm.

  It also serves G2.
- **C3:** the packages test reads `SentDependencies` from the attempt and the pass from the verdict (`farmdotnet_integration_linux_test.go:330-340`). It traces to A1, which names `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`.
- **C4:** the umask test uses `farmRunOf` and asserts on the verdict (`farmdotnetumask_integration_linux_test.go:28-33`). It traces to A1, which names the sibling `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` and asks for the same fix.

**Per decision**
- **G1 (Goal):** find why the runtime crashes: host load, the farm sandbox, or the runtime itself. This asks for an investigation, not a code change. No hunk builds it, and none needs to. The answer is in `_lym/landing/summary.md` under "Cause of the crash", and A1's rationale ("the SDK's dotnet.dll under load (also seen off-farm)") settles it. Whether the summary's evidence is sound is a claims check, outside this lens.
- **G2 (Goal):** decide whether the test should hold up against a crash rerun, for example by asserting on the farm attempt rather than the last host. C1, C2, C3 and C4 build it.
- **A1 (Added after Discussion, parent: No test seam):** fix both tests the same way. C1 builds the by-CallID part, C2 the crash logging and the non-crashed requirement, and C3 and C4 apply it to both named tests. The record rules out a test seam, and the diff adds no seam test or production change, so it matches.

**Findings:** none. Every change traces to A1 and G2, no change falls outside the record's scope, and no decision lacks the change that builds it.

Tool calls: none. Created no throwaway repositories.
