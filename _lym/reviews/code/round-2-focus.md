---
round: 2
focus:
  - "`confirmed` in internal/gatecli/ratchet.go, for a CPU rise whose re-run ran on another machine: is the re-run judged against that machine's CPU baseline of the package when one exists, as the Goal's 'stop only when the re-run is also over' asks, and do its doc comment, internal/gatecli/budgetdoc.go, the TestBudgetJudgment rows in internal/gatecli/budget_test.go and the change description in _lym/landing/summary.md agree with the code?"
  - "`touchedDirs` and `testsChangedOf` in internal/gatecli/budget.go, and BudgetStop in internal/verifytree/verify.go: for a change that edits only files under a package's fixture directory (testdata), what do the `tests changed:` clause and the stop say, and does the definition of a test file in the docs and the change description match?"
  - "The wording of the CPU cost rule in pattern/PATTERN-test-speed.md (section `A package holds to its cost baseline`), the `package_cpu_factor` comment in internal/gateslot/template.yaml, and _lym/landing/summary.md: does each state the loaded-host exception as the code applies it, and is every claim about archived logs backed by what it quotes?"
  - "`checkCosts` in internal/gatecli/ratchet.go: when one rise is skipped as loaded and another is cleared or stands, is every rise of the overrun reported on stderr and in the log?"
  - "`riseDecimals` and `RisesText` in internal/gateslot/budgetrecord.go: does any non-zero baseline, allowance, margin or measured value print as zero or as equal to a figure it differs from?"
---

The entries cover the places where this round's fixes are expected to land.
