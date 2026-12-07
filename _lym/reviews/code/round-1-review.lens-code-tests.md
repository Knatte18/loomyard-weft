```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, covering tests of the diff's critical behaviours.

**Per critical behaviour, the test that pins it:**
1. A shared build that crashed once runs once more, its rerun record is marked `rerun`, and the opted-in tier runs after the rerun passes. Pinned by the new step `a build that crashes runs once more and the tiers that opt in run after its pass` in `TestGateTest_LiveFlowsOverOneHub` (internal/gatecli/test_integration_test.go:1063-1087). Its expected values are literals, so it is not tautological, and it is a subtest of the existing broad test.
2. A build that fails without a crash signal is not rerun. Pinned by the existing step `a shared build whose shell exits while an orphan holds its output…`, which asserts `len(builds) != 1` (test_integration_test.go:1114-1116).
3. A build that crashes in both runs still fails and blocks every opted-in tier. No test pins this. The stand-in only crashes once, because the marker is created on the first run (test_integration_test.go:356-364). No step drives a second crash and checks that the gate exits 134, that the tier is blocked and that there are two build records.
4. A verify log from a call with a recovered build crash, followed by a failing tier, must be read as a tier failure and not a build failure (`gateslot.FailedTier`, used by landingshed's landing failure record). No test pins this. The only test of `FailedTier` is `SummaryLineRoundTripsThroughFailedTier` (internal/gateslot/runlog_test.go:157), which predates the diff and has no case with a failing build line followed by a passing one.
5. Red-first's reason names the crash signal when a run ends with a crash exit before any test ran. Pinned by the new row `ARunWhoseToolchainCrashedBeforeAnyTestRanNamesTheCrash` in the existing table `TestDotnetRedFirstCallRun_RunsTheChangedTestMethodsInACheckoutOfTheBase` (redfirstdotnet_test.go:193-196). It is a row, not a narrow test.
6. The red-first .NET integration test tells a toolchain crash apart from a wrong verdict. This is a new assertion inside the existing `TestGateRedFirst_Dotnet` (redfirstdotnet_integration_test.go:106-108). It is diagnostic only and needs no test of its own.

**Narrow tests that one broad test could hold:** none. Every addition is a subtest step or table row in an existing broad test.

**Findings:**
- **MEDIUM · design** · internal/gatecli/test_integration_test.go:1063. No test pins that a shared build crashing in both its first run and its rerun still fails the call and blocks the opted-in tiers. If that path broke, for example a rerun result discarded so the first attempt decides, or `buildFailure` left unset, tiers would run on an unbuilt tree or the gate would pass wrongly. Evidence: the stand-in's crash-once marker at test_integration_test.go:356-364, and the failure branch at build.go:65-70, which no test drives after a rerun. Fix: give the stand-in a crash-always mode, or a second env value, and add assertions to the new step or a sibling step of the same broad test: exit 134, two build records, the tier blocked with `blocked_by` the rerun's log.
- **MEDIUM · design** · internal/gateslot/runlog.go:1004. No test covers the verify-log shape this diff introduces: a failing build summary line (exit 134) followed by a passing rerun line and then a failing tier line. `FailedTier` returns the first non-zero line, so a later tier failure is attributed to the build, and landingshed's landing failure record is written with `Build` true and no failing tests (landingshed/verifygate.go:124-127). Evidence: runlog.go:999-1023, runlog_test.go:157. Fix: add a row to `SummaryLineRoundTripsThroughFailedTier` with that shape, together with the correctness fix the other lenses own.

Tool calls:
1. Grep for tests of `FailedTier`, the crash-once env, `noTestRanReason`, `crashSignalOf` and `buildRunRecordOf`: my context held none of the existing tests.
2. Read of the `buildRunRecordOf` helper and the build-failure step in test_integration_test.go: to confirm which build line the helper reads and whether the no-rerun path is already pinned.

No throwaway repositories created.
