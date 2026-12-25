---
round: 1
focus:
  - "`terminalGateStop` in `internal/shedadapters/burlerfix.go`: enumerate every producer of a terminal gate reason (`verifygate.go`, including the baseline merge's `!moved` and re-run paths, `redfirstgate.go`, and any composition in the gate runner between the gate's findings and `Gate.Reason`). Settle whether, for each shape, the halt reason carries the failure and its way forward, and whether any shape without a `\\n\\nFull log: ` line now puts unbounded or log-quoting text into the reason."
  - "The budget-stop check in `haltOnTerminalGate` now searches the whole lead rather than the first paragraph: settle whether any terminal reason that is not a budget stop can carry `verifytree.BudgetStopLead` there, and whether the keep-the-round versus archive-the-report choice and its resume wording stay right for each shape."
  - "Tests in `internal/shedadapters/burlerfix_test.go`: settle whether the new merge-note case matches the text the gate really emits and fails without the fix, whether a non-budget stop behind a merge note needs its own case, and whether the change to the `budgetStopClause` fixture alters what any existing case checks."
  - "Comments and commit message against the diff: settle whether the rewritten `terminalGateStop` doc comment, the comments around its callers, and the `Root-Cause` trailer describe what the code does, and whether any other place still says the halt reason keeps only the first paragraph."
---

The decision record asks for the `Code-Burler-Fix` halt reason to name the stopping run's failure and way forward.
The diff touches one function and its test, so the questions center on the reason shapes that function receives.
