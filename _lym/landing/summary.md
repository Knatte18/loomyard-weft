# Land a beam's merge task even when its merge changes no file

A beam's merge task (`<beam>-merge-in`) could make a correct merge commit whose tree equals the beam's head,
and landing then treated the work as already on the beam.
It reported an older commit with the same slug or subject as the landing, left the beam without the parent,
and teardown deleted the only branches holding the merge commit.

The work of a beam's merge task is the history it merges, so it is now judged by ancestry instead of by tree content:

- The beam holds the task's work only once the task's head is an ancestor of it, so the merge commit still lands.
  A batched landing applies the same test to a merge task's link.
- Such a landing is not recorded as an empty diff.
- Removal and teardown keep the task branch, locally and on origin, unless its commits are on another ref.
- A commit on the parent branch naming the run is no longer taken as the run's own landing
  when the task's tip from before its merge-ins already holds it: an earlier run of the same slug made it.
  This test applies to every task.

Closes #517

## Design decisions

- Only a beam's merge task changes to the ancestry test.
  Other tasks, true merges included, still count as landed once merging them would change no file,
  so work squashed onto the parent by hand is not merged again.
- Teardown treats a merge-task slug as a beam's merge task when the parent's origin record is missing or unreadable,
  so an uncertain case keeps the branch.
- `landingqueue.Entry` and the teardown job each gain an optional field, `merge_task` and `lands_by_ancestry`.
  A record written without the field reads false and gets the tree test.
- The merge-task slug form moves from `darnengine` to `fabriclayout`.

## To check by hand

- A run's own landing can still be rejected as an earlier run's, in `ownLandingCommit`
  (`internal/landingshed/finalize_queue.go`).
  The test now uses the task's tip from before its merge-ins, but if the task commits after a merge-in,
  the next merge-in keeps a tip that may hold the run's own landing.
  The parent's head, possibly another run's commit, is then reported instead.

## Merge danger

**Door:** two-way
**Blast radius:** landing
