# A budget-only gate result is never rerun, bisected or handed to a fixer, and every row gate halts on it

`budget-only-verdict-sites` · Task · feature, gate, landing, webster, weaver, loom · running · Code-Burler-Review

Decision record: [Sketch](decision-budget-only-verdict-sites.md)

Filed from the Sketch `test-package-time-budget`.

Takes: D4's reader side, before any gate prints the budget line. The line's form is fixed here and in budget-package-check alike: one line opening `budget findings: `, then the over-budget packages' import paths joined by `, `, then `; other failures: none` or `; other failures: stand`, then `; way forward: ` and the way forward; the package list holds no semicolon. This part builds `gateslot.FindBudgetFindings(log string) (packages string, othersStand bool, ok bool)` beside `FindRunnerCrash`, with the prefix constant documented on it; budget-package-check builds the renderer. The D4 criterion's last clause says no test drives the queue-batch chain gate or bisection, but `TestFinalizeQueue_BisectsAFailedBatch` in `internal/loomcli/finalize_queue_integration_test.go` drives it with memory-pressure subtests: the budget-only chain case is a new subtest there, which the criterion's observable accepts.
Delivers: D4 steps: `verifytree.Result.BudgetFindings` read in `runAndRecord`'s cascade; a budget-only predicate on `Result` beside `Unjudged()`, with `UnjudgedStop`/`UnjudgedAdvice` wording; a new `verifytree` call removing one command's verified-tree entry; every site that branches on `Unjudged()` before a rerun, bisection or fixer branches on budget-only too: the landing verify's `rerunTestFailure` and `recordFailure`, `checkHead`, `verdict`, the card fixer run, Parent-Align, the row verify, the queue-batch chain gate and bisection (which give up the batch so each run lands alone), Webster's end gate, Weaver's plan-level verify and batch gate, the loomshed darn/burler row gates' `Terminal`, `webstercli` verify and the gatecli detach fixer's `endedUnjudged`; a mixed result takes the existing path, and the landing verify's, Webster's and Weaver's rerun pass returns a budget-only result on the first result's log that halts, dropping the command's entry first at Webster and Weaver always and at the landing verify when its rerun was the whole command.
Exports: `verifytree.Result.BudgetFindings`, the budget-only predicate, the verifytree entry-removal call, `gateslot.FindBudgetFindings`

The part changes these packages:

- internal/verifytree (about 120 changed lines)
- internal/gateslot (about 30 changed lines)
- internal/gatecli (about 60 changed lines)
- internal/landingshed (about 260 changed lines)
- internal/websterengine (about 100 changed lines)
- internal/weaverengine (about 100 changed lines)
- internal/loomshed (about 45 changed lines)
- internal/webstercli (about 25 changed lines)
- internal/loomcli (about 120 changed lines)
