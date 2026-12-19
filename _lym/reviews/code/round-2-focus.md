---
round: 2
focus:
  - "internal/testreach/testcounts.go, countTests: which calls count as a subtest? Settle it against two-argument Run calls that start no subtest (for example gitexec.Run, shed.Run, runner.Run) and against literal t.Run subtests, and check that the rows in internal/testreach/changedtests_test.go and the rule as worded in the TestCounts doc comment, internal/testreach/doc.go, internal/gatecli/budgetdoc.go, pattern/PATTERN-test-speed.md and the change description agree with the code."
  - "internal/gatecli/testcounts.go, readTestCounts: what merge-base count is a moved or renamed package held to? Check a pure move, a split or merge of packages, and a genuinely new package, with the rename reading in internal/impactset and the count section of internal/gatecli/budgetdoc.go."
  - "internal/gatecli/testcounts.go, checkTestCounts, with internal/gateslot/baseline.go: whose baseline raise lifts a count finding? Check two tasks raising one package, an expired raise, and that the doc comment, budgetdoc.go, the raise help in baselineraise.go and pattern/PATTERN-test-speed.md state the same rule."
  - "internal/gateslot/baseline.go, RaiseBaselines: what does a rise made for a test count do to the package's cost baselines, and do the raise help and pattern/PATTERN-test-speed.md state that effect?"
  - "internal/verifytree/verify.go, BudgetStopLead, BudgetAdviceReturning and the BudgetOnly doc comment: for a verify stop caused by a test count finding alone, as reached from websterengine, landingshed and weaverengine, does the text name the cause and a way forward that fits it?"
  - "Texts describing budget findings or the raise verb: the comments in internal/gateslot/budgetrecord.go and doc.go, the budget-only comments and help in landingshed, websterengine, weaverengine, webstercli, internal/gatecli/detachfixer.go and internal/loomshed/verifygate.go, docs/overview.md (gatecli and gateslot entries), and contracts/stencils/darn/darn-fragment-bug-entry.md against the test-economy stencil. Do they all cover the test count, and state the condition under which the gate counts tests?"
---

The entries follow the areas the diff's test count touches: what is counted, the base it is held to, who may raise it, and the texts that report it.
