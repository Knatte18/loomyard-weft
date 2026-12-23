# Land a beam's merge task when its merge changes no file

A beam's merge task, `<beam>-merge-in`, now always advances the beam to its merge commit,
also when the merged tree equals the beam's head.

Closes #517

Before this change, `Finalize` asked whether the parent already held the work by comparing trees.
A merge that only brought in history changed no file, so it read as already landed and was never merged into the beam.
The landing was then reported as the newest commit whose `Lym-Landing` trailer named the slug.
When an earlier merge task had used the same slug, that was the earlier commit.
With no such commit it was the beam's head.
Teardown trusted the same comparison and deleted the branch that held the only copy of the merge.

What changes:

- `parentHoldsTaskWorkAt` judges a beam's merge task by ancestry: the parent must have the task's head as an ancestor.
  Landing, teardown, cancel and the parent push all read this one answer, for the local parent branch and for origin's.
  Any other task is still judged by the tree, which a squash landing needs.
- `BuildLandingChain` applies ancestry to every link that lands by a true merge, so a batch does not drop such a merge.
- `ownLandingCommit` no longer takes a landing commit that the task branch already holds.
  Such a commit was made by an earlier run of the same slug, before the fork.
- The landing of a merge task that made a commit is no longer recorded as empty,
  so its notice names the commit instead of saying that the parent stayed where it was.

## Design decisions

- A merge task is recognized by its slug and by its parent pair's origin record being marked as a beam.
  A task that only has such a slug, outside a beam, keeps the tree comparison.
- `MergeTaskSuffix` and `IsMergeTaskSlug` move from `darnengine` to `fabriclayout`, since `fabricengine` cannot import `darnengine`.
- With `landing.squash` off, a queued run whose work reached the parent by a hand squash can get a merge commit with no file change.
  It keeps the branch's history, as that setting asks.

## Tests

The existing beam step of `TestParentPush_HeldLandingsSettleWithTheirDoneWrites` now also lands a merge task whose merge changes no file,
over a beam that holds an earlier landing of the same slug.
An existing case in `finalize_landingrecord_test.go` also covers the rejected earlier commit.
No new test function is added.
The changed packages were compiled and vetted; the tests were not run while the change was written.

## Merge danger

**Door:** two-way
**Blast radius:** landing
