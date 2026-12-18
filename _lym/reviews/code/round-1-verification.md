---
round: 1
entries:
  - key: probe-pass-covers-only-first-failing-tier
    status: closed
    finding: F1
    reason: "cce8a100c and af031b32c add the onRerun hook (verifygate.go) that hands the first run's failures and budget flag to bisectBatch, failedTestsProbe sets coversGate from them, gateChainCommit takes a passing probe only when coversGate holds, the comments in doc.go and finalize_batch.go state it, and the PartialProbePasses and FailureRerunInTwoTiers rows pin it."
  - key: landing-background-states-old-bisection-rule
    status: closed
    finding: F2
    reason: "2506505e3 rewrites the Bisection bullet in pattern/PATTERN-landing.md to the rule the code now holds: a prefix passes without its whole gate only when the failed tests are every failure of the chain's gate, else it runs its whole gate."
---
