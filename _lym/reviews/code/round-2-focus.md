---
round: 2
focus:
  - "In package `internal/landingshed`, check where the `lym loom goto --to <row>` and `lym loom resume` wording is declared (`gotoResumeStep` in `verifygate.go`, the dirty-parent and parked-merge texts in `finalize_dirtyparent.go`): is it one source under `PATTERN-code-conventions`, and do the landing halt and dirty-parent texts still read as the tests and the answer key expect?"
  - "In `_lym/landing/summary.md`, `## What changes` and `## Design decisions`: which landing rows does the description say halt on a budget-only verify failure, and does that match the production callers of `verifyGate.verdict` and `checkResult` in `internal/landingshed`?"
  - "In `_lym/landing/summary.md`, `## Merge danger`: does the stated blast radius cover everything the diff can break, including `burlerengine.repairReportBeforeGate` and `verifytree.Result.BudgetAdviceReturning`?"
---

Each entry points at an area this round raised, for a fresh reading of the fixed text.
