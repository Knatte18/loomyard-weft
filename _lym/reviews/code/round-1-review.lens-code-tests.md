```yaml
lens: code-tests
outcome: reported
```

Per critical behaviour, the test that pins it:

1. **A shared build that a crash signal ended runs once more, and the opted-in tier runs after the rerun passes (the bug fix).** Pinned by `TestGateTest_LiveFlowsOverOneHub` / "a build that crashes runs once more and the tiers that opt in run after its pass", first call (`internal/gatecli/test_integration_test.go:1063-1077`). It checks exit 0, two build invocations and the tier invocation. Without the fix it fails on exit 134 and on no tier run.
2. **The rerun's record is marked `rerun`, and its log opens with the announcement line.** Pinned by the same step (`test_integration_test.go:1083-1085`).
3. **Exactly one build summary line, from the run whose exit decides.** Pinned by the same step (`test_integration_test.go:1086-1095`). Failure readers such as `gateslot.FailedTier` take the first non-zero summary line, so a stray failing line would misreport the call.
4. **A build that crashes twice fails, and the opted-in tier is blocked on the rerun's log.** Pinned by the same step's second call (`test_integration_test.go:1097-1109`).
5. **A shell that a crash signal ended reads as exit 128 plus the signal's number** (the build now calls `gaterun.TierExitCode` where it called `exitCodeOf`). Pinned by `exitcode_integration_test.go:32,39` (`kill -ABRT $$` → 134), and by `internal/gaterun/attempt_integration_test.go:97`.
6. **The tier rerun's crash detection is unchanged by the `crashSignalOf` refactor in `runnerCrash`.** Pinned by the existing `tierrun_test.go` rerun table (`abort := 128 + int(syscall.SIGABRT)`, line 51) and `farmroute_test.go:224`.
7. **Red-first's no-test-ran reason names the crash signal.** Pinned by the new row `ARunWhoseToolchainCrashedBeforeAnyTestRanNamesTheCrash` (`redfirstdotnet_test.go:214-217`). It is a row in the existing table test, not a new test, and its wording is read by code: `TestGateRedFirst_Dotnet` matches "as its toolchain crashed".
8. **A rerun whose shell is refused leaves the build undone (`e.buildDone = false`), and a call cancelled during the rerun delay returns the first attempt.** No test pins either. Each is a single refusal or cancellation branch that lands no wrong code and corrupts no record, so the rubric counts neither as a finding.
9. **The first crashed build's record stays on file beside the rerun's.** No test counts build run records: `buildRecords` counts stand-in invocations, not records. A lost first record only undercounts build runs in the timing report; that guards nothing critical, so it is no finding.

Narrow tests: none. The new build behaviour is one subtest inside the broad `TestGateTest_LiveFlowsOverOneHub`, and the red-first case is a row in an existing table.

Findings: none.

Outside this lens, for the handler or the scope lens: the new `Fatalf` in `TestGateRedFirst_Dotnet` (`redfirstdotnet_integration_test.go:106`) matches only the `noTestRanReason` crash wording. That wording is reached when the build crashes in both its run and its rerun. When the tier run crashes twice after a good build, `judgeDotnetRedFirst` (`redfirstdotnet.go:347-349`) sets `noTestRan` false, and the test still fails as a wrong verdict ("want exit 0").

Tool calls:
1. grep for `TierExitCode`, `Signaled` and `SIGABRT` in the `gaterun` and `gatecli` tests: the manifest did not show whether a test drives a signalled shell through `TierExitCode`.

Throwaway repositories created: none.
