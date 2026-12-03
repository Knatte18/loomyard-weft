```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour, the test that pins it.

**Per critical behaviour**

1. **A package failed only by a leaked process reruns whole on the same head, and a pass records it as flaky.**
   Pinned end to end by the `TestVerifyGate_RerunsATestFailureOnce` row "a package failed only by a process its tests left running reruns whole, and a pass there is flaky" (`internal/landingshed/verifygate_test.go:497-501`).
   The `TestTierRunFailures` row "a package that failed outside any test by leaving a process running is listed" (`internal/gateslot/failedtests_test.go:383-394`) and the first `TestRerunTargets` row also pin it.
2. **A package failed outside any test for another cause, such as a compile error, is still not rerun.**
   Pinned by the existing `TestVerifyGate_RerunsATestFailureOnce` row "a package that failed outside any test is not rerun" (`verifygate_test.go:493-496`), the existing `TestTierRunFailures` row, and the `TestRerunTargets` row "…with no leaked process names none".
3. **A leak line under another failure does not make a failure outside any test rerunnable.**
   Pinned by the `TestTierRunFailures` row "a leaked process named under another failure does not make a failure outside any test rerunnable" (`failedtests_test.go:395-398`).
4. **`FailedTestsCall` runs a package with no test whole, in its own call after its tier's named tests.**
   Pinned by the `TestFailedTestsCall` row "a package to run whole follows its tier's named tests in a call of its own" (`failedtests_test.go:455-466`), with a literal expected value.
5. **`FailedTests` stays unchanged for loomshed, so a leaked package names no failed test.**
   Pinned by the closing assertion of `TestRerunTargets` (`failedtests_test.go:120-123`).
6. **The line gateslot recognises is the line tmuxkit prints.**
   Pinned by `TestAfterRun_LeftoverProcesses` (`internal/testkit/tmuxkit/tmuxkit_integration_linux_test.go:132-136`).
7. **A spent halt leaves out an empty fixer-commit range and names attempts spent on an earlier, repaired failure.**
   Pinned by the `TestFinalize_GateAndFixer` subtest "a spent entry failing after a parent merge onto its let-through change…" (`internal/landingshed/finalize_gate_test.go:816-837`).
   This is halt-reason text, not data or run state, so it is not critical. No finding about its coverage.
8. **The `failAsCulprit` spent path sets `repairedEarlier`, and the batch chain gate logs a leaked-package flaky pass.**
   No test, but neither path lands code, loses data or corrupts a record, so neither is critical. No finding.

**Findings**

- **LOW**, class `consistency`, `internal/gateslot/failedtests_test.go:133-190` (`TestRerunTargets`).
  `TestRerunTargets` is a narrow test that the broad `TestFailedTests` table (`failedtests_test.go:~60-131`) could hold.
  Both functions are thin wrappers over the one reader, `failedTargets` (`internal/gateslot/runlog.go:675-735`).
  Its row "a package failed outside any test with no leaked process names none" repeats `TestFailedTests`'s row "a failure outside any test names none" (`failedtests_test.go:98-99`) through the shared reader.
  Its closing `FailedTests(leaked)` assertion is in effect another `TestFailedTests` row.
  Fix: fold the cases into `TestFailedTests` as rows that carry a second expected pair for `RerunTargets`, and drop the standalone test.

**Outside my lens, for the handler**

The `TestTierRunFailures` row at `failedtests_test.go:383-394` puts `"    stray output"` beside the leak line and expects a rerun.
That row pins a package with any extra package-level output as rerunnable, which is looser than the "only cause is a leaked process" the board entry and the new doc comments state.
The correctness lens owns that question.

Tool calls: none. No throwaway repository created.
