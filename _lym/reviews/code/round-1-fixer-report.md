---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal offered a loomshed constructor beside NewCleanGate or an inline closure using verifytree.DirtyPaths; the constructor route was taken as NewUndoCleanGate, which wraps NewCleanGate. The pin is a new TestUndoCleanGate in cleangate_integration_test.go instead of a row in TestCleanGate, because the table builds the gate through NewCleanGate."
  - id: F3
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1: `loomshed.NewUndoCleanGate` (`internal/loomshed/cleangate.go`) fails on the same paths as the clean gate, with findings that say never commit, put each changed file back as the task branch holds it, and delete each created file.
  `describeEntry` replaces the `Gate` of its `clean` entry with it; the other rows keep the commit-telling text.
  `internal/loomshed/doc.go` and the `describeEntry` doc comment name it.
  Red-check: `TestUndoCleanGate` was run with the findings swapped for the commit-telling text; it failed on the "Never commit" and "put each changed file back" assertions and on the no-"Commit each one" assertion (tier 1).
  The break was restored; `git diff` was empty afterwards.
- F3: the body of `TestRecipe_DescribeRunsTheCleanGateFirst` moved into `TestDarnVerifyBudget` in `internal/loomrecipe/darnrecipe_test.go` as a subtest; the top-level test is deleted.
  An assertion moved unchanged, so no Loosened-Check line applies. Not red-checked, since the body is unchanged and tier 0 passed for both packages.

F2 is a `decision`-class finding held by the parent; it is neither fixed nor reported here.

## Self-check

- fix-code-correctness, LOW: the `describeEntry` swap has no test of its own, since the clean gate needs a real git repository and the shedrecipe test is tier 0; deferred.
- fix-consistency, LOW: `describeEntry`'s doc comment did not name the swap; fixed.
- fix-consistency, LOW: `internal/landingshed/doc.go` agrees with the new behaviour; no change needed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- Self-check finding, fix-code-correctness (LOW): `describeEntry`'s swap of the clean entry is untested; a test needs a git repository at tier 1 or a test seam for the gate. Closing it takes a tier-1 test in `internal/shedrecipe` that builds `describeEntry` with a dirty worktree and reads the findings; the parent may ask for it.

## Rulings

None.
