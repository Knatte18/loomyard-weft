---
round: 1
entries:
  - key: budget-halt-lacks-counts
    status: closed
    finding: F1
    reason: "Commit a951de973 adds gateslot.BudgetFindingLines (budgetrecord.go:225) and verifyFailureFindings' BudgetOnly arm appends its counts to the first paragraph (verifygate.go:357), so terminalGateStop keeps them; the test's budgetStopClause is a literal with the counts."
  - key: wayforward-names-refused-verb
    status: closed
    finding: F2
    reason: "Commit a951de973 threads GotoVerb and ResumeVerb from battencli/wire.go:1644 through shedrecipe entries_burler.go:326 into BurlerFixProducer, whose wayForward() and halt resume clause use them; burlerfix_test.go:57 asserts the batten-style suffix."
---
