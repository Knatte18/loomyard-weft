# Halt every row gate on a budget-only result, with no rerun or fixer

A gate result whose only failures are test packages over their time budget is now its own verdict class, budget-only.
No site that reads a `verifytree.Result` reruns it, bisects it or hands it to a fixer.
Every row gate halts on it with the packages and the way forward.
Cutting a package's tests to meet a time is a design call for the writer, so the gate stops and says so.

## What changes

- `gateslot.FindBudgetFindings` reads the gate's budget line, beside `FindRunnerCrash`.
  The line opens `budget findings: `, lists the over-budget import paths joined by `, `, then `; other failures: none` or `; other failures: stand`, then `; way forward: ` and the way forward.
  The package list holds no semicolon.
  A second clause naming neither word reads as standing, so a malformed line never hides a failure.
- `gateslot.WithoutBudgetLines` strips budget lines from a log, for readers that must never act on one.
- `verifytree.Result` gains `BudgetFindings` and `OtherFailuresStand`, read from the log in `runAndRecord`.
  `BudgetOnly()` sits beside `Unjudged()`, with `BudgetStop()` and `BudgetAdvice()` for the wording.
- `verifytree.RemovePass` drops one command's entry from the verified-tree record, so the next `Verify` of that command on the same tree runs.
- Sites that branched on `Unjudged()` before a rerun, a bisection or a fixer now branch on `BudgetOnly()` too:
  - `landingshed`: `rerunTestFailure`, `recordFailure`, `checkHead`, `verdict`, the landing merge fixer session's `judge`, Parent-Align and PR-Review.
    `fixerEndUnjudged` is renamed `fixerEndGateHalt`, since it now covers both halts.
  - `landingshed`'s queue-batch Finalize: the chain gate and the bisection give up the batch on a budget-only result, so each run lands alone and its own Finalize judges its own touched set.
  - `websterengine`'s end gate, and `weaverengine`'s plan-level verify and batch gate (`batchGateClosure` returns a `Terminal` result).
  - `loomshed`'s darn and burler row gates, whose `Terminal` is set.
  - `webstercli verify`, which refuses with the packages under `findings.budget_findings`.
  - `gatecli`'s detach fixer, which spawns none.

## Design decisions

- A mixed result, one that also holds a test failure, takes the existing path.
  Its budget findings stay out of whatever a fixer reads: the card fixer and the Webster and Weaver verify fixers get the log through `WithoutBudgetLines`.
- When the first result of a rerunning site carries budget findings and its rerun passes, the site returns a budget-only result on the first result's log in place of the pass, and that halts.
  This holds at the landing verify's flaky rerun, Webster's end gate and Weaver's plan-level verify.
  A rerun that fails again takes the existing path.
- A passing rerun of the whole verify command records the tree as verified, so a later call would skip.
  Before halting on a carried budget finding, the site drops that command's entry with `RemovePass`, so a resume runs the gate again.
  Webster and Weaver always drop it.
  The landing verify drops it only when its rerun fell back to the whole command; a rerun of the named failed tests alone wrote no entry.
- The way forward the halt names is to cut each named package's tests to a few broad ones under `PATTERN-test-speed`, then resume.

## Checks

The new tests cover `verifytree` (budget-only and mixed results, and the entry drop followed by a run instead of a skip), the landing verify, Webster's gate, Weaver's plan-level verify, the card fixer and the `loomshed` row gate.
`TestFinalizeQueue_BisectsAFailedBatch` in `internal/loomcli` gains subtests for both the chain gate and a bisection prefix giving up the batch.

Check by hand:

- Nothing in this change prints the budget line.
  The reader is built against the fixed line form, and the renderer belongs to the budget package check, so no gate yet produces a budget-only result end to end.

## Merge danger

**Door:** two-way
**Blast radius:** gate
