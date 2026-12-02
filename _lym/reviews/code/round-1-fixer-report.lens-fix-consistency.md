Task: check the change set for twins left unchanged and sibling text gone stale (lens fix-consistency).

**[LOW] `_lym/landing/summary.md`, "Tests" section: the bullets don't list the new tests**
- The section lists coverage per package, but it was not updated for the new tests.
- The `loomcli` bullet still describes only the chain-gate give-up. The new `ABudgetOnlyBisectionPrefixGivesUpTheBatchWithNoFailedOutcomeOrFixer` subtest covers the bisection-prefix give-up.
- The `websterengine` and `weaverengine` bullets don't mention the new rows that check the cold fixers' report leaves the budget line out. Those are `TestVerifyGate_BudgetLineStaysOutOfTheFixersLogTail` and the `TestRun` subtest `BudgetFindingsBesideAFailureNamingNoTestStayOutOfTheFixersReport`.
- The Design decisions bullet was updated for the log tail, so the description now claims the behaviour but not its tests.

Checked, no inconsistency:
- **Webster:** `readOutput` is the only reader of verify logs feeding `LogTail`. The call sites at `verifygate.go:500`, `509` and `657` all take its stripped output.
- **Weaver:** the plan-level verify (`verify.go:217`) strips, and the batch gate's `failureReport` at `strand.go:189` and `194` stays unstripped. The review said to leave that one, because that report goes to the batch's own agent.
- **Webster `lym webster verify` verb:** its failure list from `ParseVerifyFailures` is unaffected.
- **Blast radius:** `gates` matches the Merge danger section and the sites the summary lists.

Tool calls (1 of 6):
1. `grep -rn "LogTail(\|WithoutBudgetLines("` over non-test Go files, to find every other site that feeds verify output into a report or log tail. The context did not show this.

No throwaway repositories created.
