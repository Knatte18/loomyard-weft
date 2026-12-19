# gate: send a branch that lacks a baseline's landing to merge its parent

A landing that lowers a package's cost baseline left older branches running the costlier tests it replaced.
Their verify step then failed with "rose past its cost baseline",
and the way forward told them to cut tests or raise the baseline, when merging the parent branch was what mended it.

The gate still fails such a package, but now names the merge:

- Each tier's baseline records which landing last lowered its counts (`counts_lowered_by`)
  and, per machine, its CPU time (`cpu_lowered_by`).
- A cost finding names that landing when the figure that rose was lowered by it,
  the parent branch holds it and the branch's `HEAD` lacks it.
- The finding line's way forward is then to merge the parent branch, commit the merge and run again.
  Tests are cut or a rise stated only if the finding still stands.
- The budget line gains a `baselines behind:` clause.
  The verify hand-back reads it and sends the run back to merge its parent branch.

## Design decisions

- The gate does not merge, since that would change the tree under test; the run that gets the finding back does.
- It does not judge against the baseline the merge base held either: the record keeps only the current one.
- A figure set where there was none, such as after a stated rise, names no landing, since it replaced no costlier tests.
- A failed read, or a worktree with no parent branch, counts the landing as held, so the usual way forward stands.
- Baselines lowered before this change name no landing,
  so a branch behind one of those gets the old way forward until a later landing lowers the figure again.

## To check by hand

- `internal/gatecli/budget_integration_test.go` `TestCostFinding_NamesALandingTheParentHoldsAndTheBranchLacks`:
  check that the ancestry cases run over real branches, with no hand-written answer from git.
- `internal/gatecli/ratchet.go` `checkCosts`:
  a package whose branch lacks the landing still fails, without a merge and re-run
  or a judgment against the merge base's baseline.
  Check that this meets the need.
- `internal/gateslot/budgetrecord.go` `CostFindingLine`:
  the line names a merge the gate never performs.
  Check that it reads as a step for the run to take.
- `internal/gatecli/ratchet.go` `lacksCommit`:
  check that a landing on another parent branch never sends a run to merge.
- `internal/gateslot/baseline.go` `foldPackage`:
  check that a finding only names a landing that lowered the figure that rose.

## Merge danger

**Door:** one-way
**Blast radius:** gate
