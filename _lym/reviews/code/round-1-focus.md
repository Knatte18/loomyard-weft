---
round: 1
focus:
  - "internal/gateslot/runlog.go `FindBudgetFindings`: does it parse the fixed line form exactly (prefix, `, `-joined packages, `; other failures: none|stand`, `; way forward: `), and return ok=false and othersStand correctly for malformed or mixed lines?"
  - "internal/verifytree/verify.go: is budget-only true only when `BudgetFindings` is set and the line states no other failure stands, and does the new entry-removal call drop exactly one command's verified-tree entry and leave the rest of the record intact?"
  - "Coverage of the `Unjudged()` sites in the record's list: landing verify (`rerunTestFailure`, `recordFailure`, `checkHead`, `verdict`), card fixer run, Parent-Align, row verify, queue-batch chain gate and bisection, Webster end gate, Weaver plan-level verify and batch gate, loomshed row gates' `Terminal`, `webstercli` verify, gatecli `endedUnjudged`. Does any site still reach a rerun, bisection or fixer on a budget-only result, since the record says the list is not closed?"
  - "Rerun pass with carried budget findings at landingshed `rerunTestFailure`, websterengine and weaverengine: is a budget-only result on the first result's log returned in place of the pass, is the command's entry dropped before the halt at Webster and Weaver always and at the landing verify only when the rerun was the whole command, and does a rerun that fails again take the existing path?"
  - "Mixed results: do they take the existing path with budget findings kept out of what a cold fixer or failed-test parser receives?"
  - "Queue-batch Finalize in internal/landingshed/finalize_batch.go: on a budget-only chain result is the batch given up with no bisection or fixer so each run lands alone, and does the new subtest in `TestFinalizeQueue_BisectsAFailedBatch` show that?"
  - "Row-name rule from the record's parent entry: does any code, test or text the diff writes or matches for the implementer row use the old name Webster where Weave is meant, in internal/loomshed and internal/weaverengine?"
  - "Doc comments and package docs the diff adds: do they follow the repository's comment conventions, and do they avoid naming the tooling (board, Sketch, decision record, D4)?"
  - "Test economy: do the new and changed tests in verifytree, landingshed, websterengine, weaverengine, gatecli and loomshed stay few and broad, or do they duplicate an existing test's coverage or assert on the way the code computes its own value?"
---

Seed focus from the decision record's D4 reader side and the diff stat of the review range.
