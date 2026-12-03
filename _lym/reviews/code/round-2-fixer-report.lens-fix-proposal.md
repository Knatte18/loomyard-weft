```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal behind F1, a tier2 farm test run under umask 077.

**Finding 1 — MEDIUM — the new test passes with the defect in place**
- Changed text: `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` in `internal/gatecli/farmdotnet_integration_linux_test.go`.
- Summary: the test cannot show the umask 077 fault, so it does not guard the fix.
- Evidence:
  - `cmd/lymfarm/main.go:251` sets `opts.NonRoot` to true whenever `-test-root` is given, and `newFarmRig` always passes it (`startServer`).
  - `internal/farmserve/serve.go:67-70` says NonRoot "creates no run user, so the runs' commands keep the server's identity".
  - `serve.go:233` calls `prepareInstallDirs` only when `!opts.NonRoot`, so in the test farm the root-mode repair never runs.
  - `lymbin.StartFarm` maps only the test's own uid, so owner bits are enough to read the 0700 kept toolchain.
  - The test therefore passes without the fix. It is not red-checkable, and it also was not red-checked here because dotnet is not on PATH (the gate run skipped it).
- A hand-written test body is not what is missing. The farm needs a separate run user, which no test farm has.
- Realistic outcome: accept the gap and say in the test's comment, or in the report, that it exercises the umask-077 path but cannot fail on the fault.

**Finding 2 — LOW — the comment above the test is not a doc comment and misdescribes the test**
- Changed text: the comment starting "The farm process keeps the umask of the test process…".
- Summary: it does not begin with the test's name, and its stated purpose (umask belongs to the process) implies a guarantee that finding 1 shows the test does not give.
- Evidence: it sits above `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` and gives no behavior contract, such as what the test pins.

**Checked, no finding**
- The umask is set after `newDotnetFarmRig` and `restore`, and before `startFarm`, so the child inherits it.
- Parallel tests of the package stay paused until the serial test ends, and `t.Cleanup` restores the previous umask.

Calls made:
1. `grep NonRoot` over `internal` and `farmkit`: to see whether the test farm runs in root mode; the context did not show it.
2. `sed` of `serve.go` lines 60-72, 228-240 and 392-408 plus a grep of `cmd` and `testkit`: to confirm that `prepareInstallDirs` is skipped under NonRoot and that the test root forces NonRoot.

No throwaway repositories created.
