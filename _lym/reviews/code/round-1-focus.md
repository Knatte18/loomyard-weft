---
round: 1
focus:
  - "tools/deploy/main_test.go: the rewrite of the production/dev table test into one test (renamed TestBuildCommand_LymLinksStatically). Does it still check what it says on both linux and darwin, or does dropping the table and the subtests lose coverage of the dev path? Does the `dev` ldflags stamp path in run() stay covered?"
  - "Goal asks to measure a static dev build's time against today's. The decision record has empty Scope/Acceptance sections and the diff and commit message carry no measurement. Is the measurement present anywhere, or is it a missed item of the answer key?"
  - "tools/deploy/main.go and doc.go: do the rewritten comments match the code (lymProgram doc, 'Either build', doc.go lines on static linking and the farm server)? Check wording against the repository's comment conventions."
  - "Call sites and other references to lymProgram(dev), the old test name TestBuildCommand_ProductionLymLinksStatically, and 'production lym' wording elsewhere in the repo (docs, other tests, README, plan files): were any missed?"
  - "Commit message: Root-Cause trailer and body accuracy against the diff; does the single commit cover the departures from the Goal (for example the test rename and the signature change)?"
---

Seed focus for round 1. The diff is small (three files in tools/deploy); the decision record holds only the Goal.
