---
round: 1
focus:
  - "spentFixersCause in internal/weaverengine/verify.go and RenderVerifyGateFailure in internal/runplan/verifyreport.go: for each failure shape (run-level entry, dirty paths, timeout, hang or watchdog quit, no named test, identities with card hint, many identities), does the stop reason promise no further repair and still keep the failing identities and the log location under the bound on a stop's cause?"
  - "finishRun in internal/weaverengine/run.go: does every path that stops because no ladder rung is left, on a first entry, a re-entry and a re-step after the halt, build the spent-fixers cause, and is the fixer count passed there accurate in each?"
  - "spentFixersCause and verifyStop: does the whole rendered stuck reason, including the parts verifyStop adds around the cause, agree with the state where the fixers are spent, including its way forward?"
  - "requireSpentFixersStop in internal/weaverengine/run_test.go and its use in reentry_test.go: would the assertions fail against the old behaviour, and do they cover the stop on both a first entry and a re-entry as the goal asks?"
  - "Doc comments and the sentence added to internal/weaverengine/doc.go, including the comment on verifyOutcome.Report: do they match what the code does and follow the repository's comment conventions?"
---

Seed focus for round 1, drawn from the goal in the decision record and the committed diff.
No finding has been judged; each entry is a question for the reviewer to settle.
