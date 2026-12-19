---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "A package with no test file at the merge base is judged against the tests of the files renamed into it, not against the whole base counts of their source packages. The proposed sum would give a split that moves one file the source package's whole count as headroom; a pure move counts the same under both. No separate pure-core row: the pairing sits in readTestCounts, and TestBudgetFindings_OverAHubsBranches covers it."
  - id: F3
    disposition: fixed-differently
    reason: "Only the task's own rise passes its count, as proposed, except on a batch's chain commit (detached HEAD with the detach marker), where any holding rise passes. That tree carries other members' stated tests under the leader's slug, so the proposed rule alone gave every such batch up (self-check finding)."
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report

## Changes

Commits, in order:

- `b9f375f56` F1, F2, F3.
  - F1: `internal/testreach/testcounts.go` counts a two-argument `Run` call only when its second argument is a one-parameter `*testing.T` or `*testing.B` literal, or its receiver is such a parameter in scope. The doc comments, `PATTERN-test-speed.md` and the change description state the rule.
  - F2 (fixed differently): `impactset.RenamedPaths` is new, and `readTestCounts` judges a package new at its import path against the renamed files' tests.
  - F3: `PackageBaselines.RaisedBy` is new, and `checkTestCounts` uses it.
- `3c70a83ca` F4, F6: the budget-only stop text, its way forward, the webstercli help and the comments name the test count.
- `ac85a5967` F7: `docs/overview.md`.
- `2ab30a3eb` F8: the bug-entry fragment.
- `9e5db67d2` self-check, F3: the chain-commit exception.
- `4af81cd5a` self-check, F6: the `HaltKind.Transient` comment says a test count finding does not pass on a second run.

`_lym/landing/summary.md` was edited for F1, F2 and F3, and `lym loom validate-description` passes.

Red checks, each by breaking the code, seeing the failure and restoring it:

- `TestChangedTests/ATwoArgumentRunCountsOnlyWhenItStartsASubtest`: with the receiver check broken, the count was 5, want 4.
- `TestBudgetFindings_OverAHubsBranches`, moved package: with the moved count zeroed, a finding of baseline 0 against 2 appeared.
- Same test, another task's rise: with any rise accepted, the expected finding was missing.
- Same test, chain commit: with chain detection off, the finding stood.
- The reworded assertions in the `loomshed`, `websterengine`, `landingshed` (`verifygate_test.go`, `fixerrun_test.go`), `weaverengine` and `shedadapters` tests: all failed with `BudgetStopLead` broken.

## Self-check

- fix-code-correctness, MEDIUM, a batch with another member's stated rise is given up: fixed as the F3 exception above.
- fix-proposal, MEDIUM, the same defect: fixed with the one above.
- fix-proposal, LOW, `Transient` comment calls a count halt transient: fixed.
- fix-code-consistency, LOW, `BudgetAdviceReturning` comment names only the cost rise: fixed; it now says "the rise is stated".
- fix-code-consistency, LOW, `budgetrecord.go` header omits the test count: disputed (premise false).

## Disputed

No review finding is disputed.

One self-check finding is: the `budgetrecord.go` header (premise false). Its first line names "the test count check", and `internal/gateslot/budgetrecord.go:3` reads "It holds the rises of the packages' test counts too."

## Deferred

Nothing deferred.

## Handed to the parent

Nothing handed over.

## Rulings

No parent ruling reached this session.
