---
round: 3
focus:
  - "Card 7 (_lym/plan/07-red-first-flow.md) removes the TestGateRedFirst cases ATestThatFailsOnTheBaseExitsZeroNamingIt and ATestThatPassesOnTheBaseExitsWithTheGreenCode in internal/gatecli/redfirst_integration_test.go. The cases run in order over one working tree, and those two call writeTest, which writes calc/calc_test.go. Does every kept case, AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage and those after it, still get the files it needs, and would it fail if testsByPackage (internal/gatecli/redfirst.go) returned one group, as card 11's deletion of TestTestsByPackage_* requires?"
  - "Card 3 removes a step that runs a marked key with explicit targets, the path that prints narrowedLine in markedScope. Does any remaining or planned test still check that line, and does the removal keep the overview's rule that no line ceiling is met by dropping a check its card keeps?"
  - "Card 10 removes a scripted row asserting that a shortage in the local rerun reaches runEnd.shortage. Does any remaining or planned test still check that, and does the removal keep the same overview rule?"
---

The first entry covers the change that answers this round's blocking defect. The other two ask about deletions of possibly sole cover.
