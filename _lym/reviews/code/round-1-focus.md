---
round: 1
focus:
  - "internal/shedadapters/burlerfix.go Call, the new gateRetired branch: does it fix the root cause of issue #496, or only one path to the 'no accepted review' halt? Check whether a review routed Stuck to the fix row, then a goto and a resume, can still reach the refusal."
  - "internal/shedadapters/burlerfix.go markGateRetired, gateRetired and the clearing in Call: can a stale GateRetired mark survive into a later fix of the same round number, for example after a goto to the review row, and wrongly hand on instead of refusing?"
  - "internal/shedadapters/burlerfix.go fixedExit: is the mark written on every exit that archives the round and returns the counted Stuck, and only on those? Compare with the changed-review exit and the terminal-gate exit."
  - "internal/shedadapters/burlerfix.go Call hand-on: is returning BudgetExempt Stuck with an empty Path consistent with how the Bouncer treats the original counted Stuck, including the ordering of the cancel check and the log line?"
  - "internal/shedadapters/burlerfix_test.go gate-failed and changed-review test: does the added second Call check the changed-review case still refusing, and does it cover the mark being cleared by a later fix? Judge test economy and whether the test still checks what its comment says."
  - "Doc comments in burlerfix.go, doc.go, roundsnapshot.go and burlerfix_test.go: do they agree with the code and follow the repository's comment conventions, including the file-header sentence lists and one sentence per line?"
---

Seed focus for round 1 of the diff e11482f..HEAD. The change adds a gate-retired mark to the round snapshot record, so a resume after the gate-failed Stuck exhausted the bounce budget hands on instead of failing with "no accepted review". The record's Goal asks whether the root cause is covered, which is the first question.
