---
verdict: APPROVED
---

# Code review, round 1

The diff makes the change both issues in the board entry ask for, and the review found no defect.
The three lens forks returned no findings, and the handler's own review found none.
`lym gate test ./internal/shedadapters ./internal/loomshed` ran tier0 only and exited 0: 1444 passed, 0 failed, 9 skipped.

## Focus questions

**Shapes of a terminal gate reason.**
Each terminal shape carries its failure into the halt reason, and its way forward where the gate gives one:

- A budget-only stop holds the packages, their counts and `way forward:` ahead of the log line (`verifyFailureFindings` in `internal/loomshed/verifygate.go`).
- An unjudged stop holds what stopped the run, the runs at fault and the resume advice in the same place.
- A parent merge puts its note ahead of either stop, whether the merge moved the tree, left it as it was, was refused or failed (`MergeForBaselines` in `internal/verifytree/parentmerge.go`).
  The note no longer hides the stop.
- The CPU watchdog paragraph, when present, is now kept. It is a fixed sentence and quotes no log.
- The red-first gate writes the same `Full log:` separator after its stop.
- The drift gate's terminal text has no `Full log:` line and comes through whole. It is one newline-joined block, so the result is the same as before.

`evaluateGate` in `internal/shuttleengine/wait.go` copies the findings to the reason unchanged.
`repairReportBeforeGate` and the row fixer wrap in `internal/gatefixer/rowgate.go` add nothing to a terminal result.
The trim in `checkGates` leaves the separator intact.
The quoted log always follows the first `Full log:` line, so it stays out of the reason.

**Budget-stop check over the whole lead.**
In the shapes above, only `BudgetStop` writes `verifytree.BudgetStopLead`, and the verify gate uses it only for a budget-only result.
No other terminal shape read here matches.
A budget stop behind a merge note now follows the rule `haltOnTerminalGate` already documents:
the round is kept when its fixer report passes the check, and the fixer runs again otherwise.

**Tests.**
The new row's merge note has the wording `MergeForBaselines` writes for a merge that moved the tree.
By reading, the row fails on the old code, which returned the merge note and the log path without the stop.
A non-budget stop behind a merge note takes the same cut, and the row for a stop no test judged covers its archive branch, so it needs no row of its own.
`BudgetStopLead` already ends in a space, so the `budgetStopClause` change removes a doubled one and alters no other row's check.

**Comments and commit messages.**
The `terminalGateStop` doc comment describes the new cut, and the comments on `haltOnTerminalGate` and `fixedExit` still hold.
The `Root-Cause:` trailer names the defect the diff removes.
The searches found no other text that says the reason keeps only the first paragraph.
