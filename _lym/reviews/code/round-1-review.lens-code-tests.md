```yaml
lens: code-tests
outcome: reported
```

I reviewed the diff's tests through the code-tests lens: for each critical behaviour, the test that pins it, and any narrow tests a broad one could hold.

**Critical behaviour → test that pins it**

1. **The order in which `farmcore.AttemptEndOf` picks an attempt's end.** It must give a result's verdict before a deadline, a cancel or an error, and put low free space, a refusal and a broken JUnit file ahead of a verdict. A wrong order lets a run with no verdict judge the code. Pinned by `TestAttemptEndOf` (`internal/farmcore/attempt_test.go:139-185`). Every row asserts a literal `AttemptEnd`, so the test does not recompute the code's own result.
2. **gatecli passes `Refused: result.Refusal != ""`.** Pinned by the fallback case "a farm run over the package budget whose re-run has no verdict on the farm" (`internal/gatecli/farmroute_integration_linux_test.go`). Its fake lease returns `RunResult{Refusal: …}, true, nil` (`farmroute_integration_linux_test.go:71-73`), and the case wants the line "has no verdict".
3. **A finished pytest attempt whose whole JUnit file came back is judged.** gatecli passes `ResultsFile: results != nil` and `ResultsWhole`. Pinned by the pytest-recording attempt row (`internal/gatecli/farmattempt_integration_linux_test.go:279-286`).
4. **A finished pytest/JUnit attempt whose JUnit file did not come back whole is no verdict.** None. The only test that reached this path was the live row "a pytest tier that writes no JUnit file is no verdict", which the diff removes (old `farmattempt_integration_linux_test.go:367-374`). The `TestAttemptEndOf` row pins only the decision once the facts are handed in. If the gatecli mapping `ResultsFile: results != nil` broke (`internal/gatecli/farmattempt.go:618`), a run with no results file would fall through to `EndVerdict` and be judged on exit code. That lands a verdict on a run whose results never came back.
5. **gatecli passes `LowFreeSpace`.** The farm's detection is pinned by `internal/farmserve/runsession_integration_linux_test.go:522`. No test pins the gatecli mapping, but if it broke the run would still be judged on its own outcome rather than land wrong code, so it is not critical and gets no finding.
6. **The deadline, cancel and no-result ends through gatecli.** Pinned by the attempt rows that remain (`farmattempt_integration_linux_test.go:307`, `409` and `431`).
7. **A local rerun after a no-verdict farm attempt.** Pinned by `rerunLocallyAfterTheServerIsCut` (`internal/gatecli/farmrun_integration_linux_test.go:1023-1050`).
8. **A farm server started under umask 077 still runs the .NET toolchain.** Pinned by `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (`internal/gatecli/farmdotnetumask_integration_linux_test.go`).
9. **The .NET farm gets only the packages it lacks, once.** Pinned by `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, through its `SentDependencies` and farm-cache assertions (`internal/gatecli/farmdotnet_integration_linux_test.go`).

**Narrow tests:** the diff adds only `TestAttemptEndOf`, which is one table test. No finding.

**Findings**

- **MEDIUM, class design.**
  - Location: `internal/gatecli/farmattempt.go:618` (the facts mapping) and `internal/gatecli/farmattempt_integration_linux_test.go` (the removed row).
  - Summary: no test now catches a break in gatecli's results-file facts (`ResultsFile`/`ResultsWhole`). A break would turn a finished pytest/JUnit farm attempt with no whole JUnit file from no-verdict into a verdict judged on exit code.
  - Evidence: the removed row at old lines 367-374; `farmattempt.go:616-619`; the surviving pytest row covers only the whole-file case (`farmattempt_integration_linux_test.go:279-286`).
  - Fix: pin it with a cheap test where one exists, for example a `runFarmAttempt` case over a fake lease that finishes with no results chunk. Otherwise defer to the parent as an accepted gap.

I created no throwaway repository.

Tool calls:
1. Listed gatecli's farm test files and grepped for pytest/JUnit and refusal wiring in tests, to find which test still reaches the dropped paths; the manifest had none of those call sites.
2. Read the surviving pytest attempt row, the fake lease `Run` in `farmroute_integration_linux_test.go` and the `farmResultsFile` tests, to check whether the results-file and refusal facts mapping is still pinned; my context held neither.
