```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff `c2790ac9d..HEAD`. For each critical behaviour, I name the test that pins it, or none.

**Critical behaviours and the tests that pin them**

1. **A prefix whose probe passes still runs its whole gate before it can land.** A break here lands wrong code.
   - Test: none.
   - No test drives `gateChainCommit` or `bisectBatch` with a non-empty probe.
   - The gates in `TestFinalizeQueue_BisectsAFailedBatch` (`internal/loomcli/finalize_queue_integration_test.go:1905-1911`, `2102-2103`) print a tier summary line but no `gateslot.FailureReportHeader` report that names Go tests. So `failedTestsProbe` always returns `""` there and the probe branch at `internal/landingshed/finalize_batch.go:459-472` never runs.
2. **A probe that fails again marks the prefix failing, skips the whole gate, and blames the bisection's culprit.** A break that wrongly reads a repeat as a pass lands wrong code.
   - Test: none in the flow, for the same reason as item 1.
   - `TestVerifyGate_RepeatsFailure` pins only how `repeatsFailure` classifies the probe's result. It does not pin how `gateChainCommit` uses that answer.
3. **A probe result that judged no code counts as no repeat, so the whole gate still runs.** This covers a timeout, a crash, budget findings alone, a shell that could not start, a skip and no command.
   - Test: `TestVerifyGate_RepeatsFailure` (`internal/landingshed/verifygate_test.go`, added test, rows TimedOut, RunnerCrash, BudgetOnly, CouldNotStart, Skipped, NoCommand).
   - It does not cover the wiring that follows that answer (items 1 and 2).
4. **The same-head rerun no longer runs the whole verify again for a failure that cannot be named.**
   - Test: `TestVerifyGate_RerunsATestFailureOnce`, row "a failure naming no Go test is not rerun", which asserts `wantCommands: []string{gateLandingCall}`.
5. **A failed rerun is judged on the rerun's log, and a flaky pass reaches the landing texts.**
   - Tests: `TestVerifyGate_RerunsATestFailureOnce` (its rerun rows now use `goFailure`), `TestFinalize_FlakyGateFailureLands` and `TestNewFinalize_WiresTheGateFlakyPassesIntoTheLandingTexts`.
   - Every assertion these tests had at the review base is kept, except the `wantDropped` check of the deleted `dropPass` behaviour.

**Findings**

1. **MEDIUM · design · `internal/landingshed/finalize_batch.go:459-472`**
   - Summary: the bisection's probe wiring has no test. Nothing fails if `gateChainCommit` takes a passing probe as the prefix's pass and skips the whole gate, which lands wrong code. Nothing fails either if it ignores a repeated failure.
   - Evidence: `internal/loomcli/finalize_queue_integration_test.go:1905-1911` and `2102-2103`. The batch gates there write no failure report that names Go tests, so `failedTestsProbe` returns `""`.
   - Fix: add a row to `TestFinalizeQueue_BisectsAFailedBatch`. The whole chain should fail with a Go-test failure report, and the gate should record each call. The row asserts three things:
     - a prefix whose probe fails again runs no whole gate;
     - a prefix whose probe passes runs the whole gate;
     - only prefixes that passed the whole gate land.
2. **LOW · design · `internal/landingshed/verifygate_test.go`, `TestFailedTestsProbe_RunsOnlyNamedGoTests` and `TestVerifyGate_RepeatsFailure`**
   - Summary: these are narrow per-helper tests that one broad bisection test could hold.
   - The GoTestFailure, TestThatIsNotGo and BuildFailure rows re-pin how `failedTestsRun` parses a log. `TestVerifyGate_RerunsATestFailureOnce` already pins that: "a Go test failure reruns its failed tests alone", "a failure naming no Go test is not rerun" and "a build failure is not rerun".
   - Only the NoLog and UnreadableLog rows are new coverage.
   - The classification in `TestVerifyGate_RepeatsFailure` fits as rows of the broad flow test proposed in finding 1, or of a tier0 `gateChainCommit` table.
   - Fix: drop the three duplicate rows from `TestFailedTestsProbe_RunsOnlyNamedGoTests`, and move the probe's behaviour into the broad bisection test from finding 1.
3. **LOW · design · `internal/landingshed/verifygate_test.go`, `TestFailedTestsProbe_RunsOnlyNamedGoTests` (the `goRerun` it builds)**
   - Summary: the expected probe call is computed with `gateslot.FailedTestsCall`, the same function `failedTestsRun` calls, so that row passes by construction.
   - Fix: assert a literal call, as `TestVerifyGate_RepeatsFailure` does with `lym gate test --wait --stop-on-fail --tier 0 example.com/m/a -- -run '^(TestA)$'`.

Tool calls: none. Everything came from the inherited context. I created no throwaway repository.
