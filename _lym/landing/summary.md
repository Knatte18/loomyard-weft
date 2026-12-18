# Close the gaps left in budget-only test failure halts

Closes #499
Closes #506

A test run whose only failures are packages over their time budget or cost baseline cannot be fixed by a rerun or a cold fixer.
Most of what these issues ask for is already in the code; this change closes the two gaps that remain.

## What changes

- **No fixer-report rewrite demand on a terminal stop.**
  `burlerengine`'s `repairReportBeforeGate` appended "Rewrite this round's fixer report…" to every failing check of a fix half.
  It now returns a `Terminal` result as it is.
  A terminal result, such as a budget-only stop, ends the fixer session with no re-prompt,
  so the demand asked for a repair that never happens and cluttered the halt text.
- **The landing halt names how to resume.**
  A budget-only failure of a landing row's verify (Finalize, Publish) halts the row.
  Its way forward used to end in "then resume it", without saying how to get the run back to that row.
  It now ends with `run "lym loom goto --to <row>" and "lym loom resume" in the task worktree`,
  after the existing choice between cutting the package's tests and `lym gate baseline raise <package> --reason <why>`.
  `verifytree.Result.BudgetAdviceReturning(returnStep)` renders the shared advice with any return step.
  `BudgetAdvice` still ends in "resume it", which the darn-write and fix rows keep.

## Design decisions

- **Already done, so not changed here:**
  - *Halt at once, skipping the review and fix rounds.*
    The Code-Burler-Fix row has halted on the first terminal failure since `ae6031ec5`, so the Code-Bouncer loop no longer runs.
    Darn-Write has no `on_stuck`, and Finalize halts with `LandingStopPrefix`,
    so every place a budget-only failure can show up blocks right there.
  - *Don't block landing on packages the change didn't touch.*
    The budget and cost checks in `gatecli` (`judgeBudget`, `checkCosts`) already let through, with a notice, any package that has no file in the diff from the parent merge base.
    The landing stops quoted in #499 named packages whose files those changes did edit.
    Their CPU-time findings on a busy host were then fixed by `3c99af8d3`.
- The return step uses the halted row's name, which the verify site already passes in as its producer.
  So a Publish halt names `--to Publish`, and a Finalize halt names `--to Finalize`.
- The landing text uses the loom verbs, as Finalize's dirty-parent messages already do.
  A batten-driven run would use `lym shed goto` in their place.

## To check by hand

- Not run here: a landing whose verify fails only on a touched package's cost baseline.
  The halt reason should end with `"lym loom goto --to Finalize" and "lym loom resume" in the task worktree`.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
