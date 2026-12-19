# Send a branch that predates a baseline cut to merge its parent first

A package's cost baseline is lowered when its cheaper tests land.
Any branch forked before that landing still runs the older, costlier tests.
If such a branch touches the package, the cost ratchet failed it with "rose past its cost baseline".
That finding's way forward could only say to cut tests or to raise the baseline.
Merging the parent branch fixes it, but people only found that out by hand.

## What changes

- **The baseline names its landing.**
  A `TierBaseline` in the cost baseline record gains `lowered_by`.
  This is the landing commit whose measurement last set or lowered one of its judged counts or a CPU time.
  `gateslot.SettleMeasurement` takes the landing commit.
  Finalize passes in the landing commit it already reads, or an empty commit when that read failed.
  Kernel counts are not judged, so lowering one of them leaves `lowered_by` unchanged.
- **The ratchet checks the branch against that commit.**
  When a touched package's cost finding stands, `internal/gatecli/ratchet.go` reads whether HEAD of the worktree holds the baseline's `lowered_by` commit.
  It reads this in-process through `fabricengine.CommitExistsAt` and `fabricengine.HeadContains`, once per commit per call.
  If the repository lacks the commit, the branch lacks it too.
  If the ancestry read fails, the failure is logged and the commit counts as held, so the finding keeps its usual way forward.
- **The finding names the merge.**
  `CostOverrun` gains `lacked_commit`.
  The finding line names the commit ("this branch lacks <commit>, the landing that set that baseline").
  Its way forward is to merge the parent branch and run the same command again.
  Cutting tests or stating a rise is only for a finding that still stands after the merge.
  The finding still fails the run, so a genuine rise cannot pass unjudged.
- **The budget line and the hand-back carry it.**
  `gateslot.BudgetLine` adds an optional `; baselines behind: <packages>` clause before the way forward.
  `FindBudgetFindings` reads that clause into `BudgetLineFacts.BaselinesBehind`.
  `verifytree.Result.BudgetBaselinesBehind` carries it.
  `BudgetStop` names those packages.
  `BudgetAdviceReturning` then sends the run back to merge its parent branch, not to cut tests or raise the baseline.
  The budget line's own way forward also names the merge before cutting tests.

## Design decisions

- The change merges the parent branch rather than judging against the baseline the merge base held.
  The record keeps only the current baseline per tier, so the merge base's baseline is not known.
  After the merge, the package is judged against the current baseline as before.
- The new clause is left out when no package is behind, so budget lines without it read exactly as they did.
  A parser that predates the clause still reads the clauses before it, since each clause ends at a semicolon.
- Baselines recorded before this change have no `lowered_by`.
  They are judged as before until a landing sets or lowers them.

## To check by hand

- On a hub, land a change that lowers a package's baseline.
  Then run the verify gate on an older branch that touches that package and runs its costlier tests.
  The cost finding line should name the landing commit.
  The hand-back should send the run to merge its parent branch.

## Merge danger

**Door:** two-way
**Blast radius:** gate
