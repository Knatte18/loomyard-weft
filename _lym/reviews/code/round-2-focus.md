---
round: 2
focus:
  - "In internal/landingshed/finalize_batch.go `gateChainCommit`, settle whether a passing or skipped probe now passes a bisection prefix only when the probe's tests hold every test the chain gate's first failure report named. The rerun in internal/verifygate/verifygate.go `checkResult` returns the rerun's result, and the rerun stops at the first tier whose tests fail again. A chain that failed in two tiers must still run the prefix's whole gate."
  - "Check that the comments describing the probe rule (internal/landingshed/doc.go, finalize_batch.go near the bisection and `gateChainCommit` docs, and the `failedTestsProbe` doc in verifygate.go) state what the code does, and that pattern/PATTERN-landing.md's Bisection bullet matches the rule the code holds."
  - "Check that TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns, or the bisection flow test, has a row for a chain that failed in two tiers where the probe holds only part of the failures and passes."
---

Round 2 re-reviews the fixes for the probe-coverage rule and the landing background text.
