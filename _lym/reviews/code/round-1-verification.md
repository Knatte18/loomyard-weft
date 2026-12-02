---
round: 1
entries:
  - key: cold-fixer-log-tail-carries-budget-line
    status: closed
    finding: F1
    reason: "b7d688d0a makes readOutput in verifygate.go return gateslot.WithoutBudgetLines (used by the timeout, hung and opaque-failure paths) and passes the filtered output to failureReport in weaverengine/verify.go, with a test each and the summary.md claim corrected."
---
