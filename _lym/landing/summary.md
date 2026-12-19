# Fail a run that adds tests to a package past its merge base's count

Test suites regrow because a new top-level test function is the easiest test to write,
and no limit counted tests: the cost baseline counts processes, git calls and time, so tests that spawn nothing grow freely.
This change makes the rule "add a row, not a new test" both written and checked.

## What changes

- **A test count check beside the cost ratchet** (`internal/gatecli/testcounts.go`).
  For each Go package whose test files the change touches, the check counts the package's top-level test functions
  and subtest calls, both in the tree under test and at the merge base with the parent branch.
  A package that holds more fails the run with a finding line that names both counts,
  and the closing budget line names the package like any other budget finding.
  The way forward is a row or an assertion in an existing table-driven test or flow,
  or `lym gate baseline raise <package> --reason <why>` when no test of the package covers the new test's area.
  A stated rise holds the package open until its change lands, as it already does for a cost.
- **The count** (`internal/testreach/testcounts.go`, `TestCounts`) is static and parses the files' text.
  A subtest call is any `Run` method call with two arguments, so a table-driven test's loop counts once
  however many rows its table holds, and adding a row leaves the count unchanged.
- **The run record** gains `test_count_findings`. `gateslot.TestCountFindingLine` renders the finding with the budget finding prefix,
  so every reader that drops or finds budget lines, a cold fixer's log filter among them, treats it the same way.
- **The texts.** The test-economy stencil, the bug-entry passage and the code, plan and harden review rubrics now say:
  a fix adds a row or an assertion to an existing table test or flow,
  a new top-level test function comes only when no test of its package covers the area, and the change description names it,
  and a finding that asks for a test names the table or flow it extends.
  `pattern/PATTERN-test-speed.md` gets a section on the test count, and its `PATTERN.md` entry names it.
- The red-first file-set reading moved into `testFileSets`, which the red-first check and the count now share.

## Design decisions

- **The baseline is the merge base's tree, not a stored record.**
  Nothing needs to be folded in at landing. A landing that cuts tests lowers the baseline for every branch that holds it,
  and a branch behind its parent is compared with its own base, so a cut it has not merged yet raises no false finding.
- **The check runs in the same calls the cost ratchet judges.** That means a call inside a hub over whole packages:
  no copies, temporary checkout, test filter or cost-changing flag, and no guard run.
  Every tier run that holds the package reports the finding.
- **One raise verb.** `lym gate baseline raise` serves both rises.
  A raise for a new test therefore also drops the package's cost baselines until the landing sets them again.
- **Every two-argument `Run` call counts**, helpers' and benchmarks' included.
  The count needs no type information that way, and it still sees each literal subtest a change adds.
- **No shipped instruction-delivery entry holds the test rules**, so the `PATTERN.md` entry and the stencil are the texts runs read.
  Both are updated.
- **The review rubrics carry one sentence of the rule.** `PATTERN-test-speed` otherwise has rubrics only point at the stencil,
  but this rule is meant to bind reviewers directly.
- `TestCostFinding_NamesALandingTheParentHoldsAndTheBranchLacks` is renamed `TestBudgetFindings_OverAHubsBranches`.
  It now also drives a branch that adds a test to a package, expects the finding, and expects it gone after a stated rise.
  The count's own cases are new rows of `TestChangedTests`.

## To check by hand

- Neither test was run by hand before this description was written.
  `internal/gatecli`'s integration test above needs git and a hub fixture.

## Merge danger

**Door:** two-way
**Blast radius:** gate
