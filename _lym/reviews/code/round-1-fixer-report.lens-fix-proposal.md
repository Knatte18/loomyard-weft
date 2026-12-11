```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal that the fixer carried out (the tier-0 row in `TestRunFarmAttemptJudgesOnTheCallersSide`).

**LOW** — the proposal's fallback, "leave the runner side to the tier-0 row above", does not cover the runner side.
- **Changed text:** the new row "the extra toolchains the farm run had are kept for the carried-program check" in `internal/gatecli/farmattempt_test.go`.
- **Summary:** the row feeds `ExtraToolchains` straight from the stub lease's `RunResult`. It never runs `internal/farmserve/runner.go:232` (`result.ExtraToolchains = request.ExtraToolchains`) or the listener's decode and re-encode. If either is dropped, the field reaches gatecli nil, the row still passes, and the review's premise (a carried-program skip stands unrun) holds for that hop.
- **Evidence:**
  - No test file under `internal/farmserve/` calls `runRequest(`; the grep matched none.
  - The only farmserve test that sets `ExtraToolchains` is `provision_test.go:79`, which tests provisioning and not the run result.
  - The row's own lease is `endedLease{result: farmwire.RunResult{Started: true, ExtraToolchains: ...}}`, so it never goes through the runner.
- **Proposal gap:** the review named this runner-side gap as unverified and accepted leaving it. The fix closes the gatecli hop only. Closing the runner hop needs a farmserve test that drives `runRequest` with `ExtraToolchains` set and asserts the result. That test would need a real toolchain directory, which `findToolchain` requires, so it would be a more expensive tier.

No other case found where the proposed row is wrong. The row passes the bare `farmwire.Toolchain` literal values directly, `slices.Equal` works because `Toolchain` is comparable, and the red-check showed the row fails once farmattempt.go's copy is removed.

No throwaway repositories created.

Tool calls:
1. `sed`/`grep` on `internal/farmserve/runner.go` (lines 105–125 and 220–236), the farmserve tests and the farmlisten relay. My context had only the grep line for `runner.go:232`, not the function body, and did not show whether any test calls `runRequest`.
