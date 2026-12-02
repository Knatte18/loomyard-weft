---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (commit `b7d688d0a`): Webster's `readOutput` returns `gateslot.WithoutBudgetLines` of the log, which covers every `LogTail` the gate writes.
  Weaver's `runVerify` passes the stripped output to `failureReport`; the batch gate call is left as it was.
  New tests, each red-checked by removing the strip and seeing the test fail with the budget line in the report or log tail:
  - `TestVerifyGate_BudgetLineStaysOutOfTheFixersLogTail`, which failed on `report log tail = "build failed: boom\nbudget findings: ..."`.
  - the `TestRun` subtest `BudgetFindingsBesideAFailureNamingNoTestStayOutOfTheFixersReport`, which failed on the report and the fixer prompt holding the budget line.
  The Weaver fixture's `verifyScript` gained a `rawLog` field for the opaque log.
  The review proposed a row in each existing budget table; those tables assert a terminal halt, so each got a separate test instead.
  The change description's Design decisions line now says the log tail leaves the budget line out, and its Tests section names the new tests.
- F4 (same commit group as F1, through the shared change description): the blast radius reads `gates`; `lym loom validate-description` accepts it.
- F2 (commit `a9a1906c5`): new subtest `ABudgetOnlyBisectionPrefixGivesUpTheBatchWithNoFailedOutcomeOrFixer` in `TestFinalizeQueue_BisectsAFailedBatch`.
  Red-checked by removing the `case result.BudgetOnly()` branch of `bisectBatch`: the subtest failed on a stuck outcome from the fixer session.
- F3 (commit `e5ffb10fe`): the file header and the Long help of `lym webster verify` name the budget-only refusal.
- F5 (commit `68d5862a0`): `TestVerify_ReadsTheRunnerCrashAndTimeoutLines` has a literal `wantBudgetOnly` column.
  Red-checked by dropping `!r.OtherFailuresStand` from `BudgetOnly`: the "a budget line beside a failed test" row failed.
- Gate repair: two comments the gate flagged were rewritten one sentence per line, in the Webster test's doc comment and the bisection subtest.
  No code changed, and the commit for it follows this report.
- Every break was restored; `git status` was clean afterwards.
- The change description sits under `_lym`, a separate repository, so its edits are on disk but in no commit of this worktree.
- Gate: tier0 over the webster and weaver packages passed with no failures.
  Tier1 over `loomcli` and `verifytree` showed no failures before the red-checks.
  `lym gate test --tier 1` read the filter I passed after `--` as a package, so that run covered the whole packages.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the Tests section of the change description did not list the new tests; fixed, the section now names them.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
