---
round: 1
entries:
  - key: hand-written-gatecli-output-in-tests
    status: closed
    finding: F1
    reason: "af177cb78 removes refusedCall, shortRun and the LintStep row from run_test.go, drives the refusal and lint cases through gatecli.RunGate in the tier1 TestRunVerify_OverARealHub, and checks FailedRuns and ShortageNote in TestFailedRunLabel; c6f066eda builds the budget line with gateslot.BudgetLine."
---
