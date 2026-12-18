---
round: 1
focus:
  - "Loaded-host CPU rises (`execution.confirmed` and `checkCosts` in internal/gatecli/ratchet.go): follow a run whose rise is unconfirmed through to what it writes and who reads it, including baseline and finalize-measurement updates, pass carrying, the run record's new `cost_unconfirmed` list and every reader of the sibling cost lists. Settle whether each treats it as intended, also when one overrun holds both a loaded CPU rise and a standing count rise."
  - "The `tests changed:` clause (`testsChangedOf` and `touchedDirs` in internal/gatecli/budget.go, `Result.BudgetStop` in internal/verifytree/verify.go): settle whether the statement the stop makes is true in every case that can print it, such as a call where the touched set was never read from a diff, a guard or non-Go tier run, a diff taken after a parent merge, and a change under a test-only directory such as testdata."
  - "The changed formats of the budget line and of `RisesText`: search the whole repository, code, tests, docs and stencils, for other producers, parsers or quotations of either, and for other callers of `FindBudgetFindings` or other sites that compose a budget stop. Settle whether any was missed."
  - "Scope against the Goal's five items: the change description says some were already in place and that the tolerance or median item is met by the loaded-host rule. Check each claim against the code as it stood at the base commit and against the failures the Goal quotes."
  - "`riseDecimals` and `measureText`: settle whether any reachable combination of measured, allowed, baseline and margin still prints figures that read as equal or a margin that reads as zero, and whether the tests exercise the branches they claim to."
---

Round 1 has no prior findings. The decision record holds only the Goal, with empty Decisions and Acceptance criteria, so scope is measured against the Goal text.
