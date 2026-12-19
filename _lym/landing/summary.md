# Fail `lym gate test` when a Go package grows its test count

Test suites regrow because a new `Test…` function is the easiest way to meet a red-first check or a review finding,
and the cost baseline counts processes, git calls and time, so tests without git grow freely.
This change states the rule in the texts agents read.
Code holds each package's net test count, so a new test passes when the same change removes another from the package.
Review holds the rest of the rule.

## What changes

- **The rule.** A fix or a new case is a row or an assertion of an existing table-driven test or flow.
  A new top-level test function or file comes only when no test of its package covers the area,
  and the change description names it.
  A review finding that asks for a test names the table or flow it extends.
  It is written into the test-economy stencil, the bug-entry fragment, the plan, code and harden review rubrics,
  `PATTERN.md` and `pattern/PATTERN-test-speed.md`.
- **The check.** `lym gate test` fails a Go package that declares more tests than at the merge base with the parent branch.
  The finding names both counts, and `lym gate baseline raise <package> --reason <why>` is the way past it.
  Stop messages for over-budget packages now name the test count beside time and cost.
- **The record.** A run record gains `test_count_findings`.

## Design decisions

- A count is a package's top-level test functions plus its subtest calls, read from the source by `internal/testreach`.
  A table's loop counts once, so added rows are free.
- The baseline is the merge base's tree, not a stored number, so a landing that cuts tests lowers it.
- Only packages whose test files the change touches are counted, in the calls the cost ratchet judges, bar guard runs.
  With no parent branch, or when the count cannot be read, nothing is judged.
- A package with no test file at the merge base is compared with the test files renamed into it,
  so a moved or renamed package passes.
- A stated rise lifts the finding only in the calls of the worktree that stated it.
  On a batch's chain commit, which carries other work, any holding rise lifts it.
- There is one raise verb for cost and count, with no count-only kind.

## Known limits

- Moving test files into a package that already has tests raises that package's count and draws a finding,
  though no test was added; the way past it is a raise.
- A landing halt on a test count alone counts as transient,
  so under `beam.autonomy: full` it gets one re-run that cannot pass.

## To check by hand

- Raising a package's test count also drops its cost baselines until the landing sets them again.
  Check that this cost of a raise is acceptable; it is stated in `pattern/PATTERN-test-speed.md`,
  section "A package holds to its test count".

## Merge danger

**Door:** two-way
**Blast radius:** gate
