---
round: 1
entries:
  - key: codebudgetzero-no-risk-overlay
    status: closed
    finding: F1
    reason: "internal/loomcli/landingdeps.go codeBudgetZero now calls withHubRiskBudget (riskbudget.go: gate.yaml load, absent kept as zero config, other errors returned, then withRiskBudget) before the Soft == 0 check, and TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget in riskbudget_integration_test.go pins a low-risk Markdown commit turning it true over a layered budget of 2."
---
