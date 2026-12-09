# beam merge-parent: review the merge only when it conflicts

`lym beam merge-parent <slug>` used to file a darn task with the code review of the merge turned on, whatever the merge held.
A beam holding no commits of its own, only behind its parent, got the same review as a merge that needed conflict settling.
The beam's own pull request reviews the merge again, so that first review has value only when the merge stops on a conflict.

Closes #426

## What changes

- The verb now asks `ParentConflicts` whether merging the parent into the beam's head stops on a conflict.
  It is the check `ready` and the pull request verbs already use.
- When the merge conflicts, the filed task is what it was: the code-review budget is the hub's, or one round when the hub's is lower, with a hard cap above it.
  Its body still tells the review to look at the merge alone.
- For any other merge, a beam only behind its parent included, the task's run settings set the code-review budget to 0, which turns the review off.
  The body drops the review paragraph.
- The verb's result carries a new `code_review` field, true when the review is on.
  The hub's review budget is read only for a conflicting merge.
- A failure to read the conflict state refuses the verb, naming `lym beam merge-parent <slug>` as the rerun.
- The help text, the `internal/beamcli` package documentation and `docs/overview.md` describe the new behaviour.

## Design decisions

- The task is still filed for a beam only behind its parent, and its landing still writes a true merge commit, as for any merge.
  The verb does not fast-forward the beam branch itself.
  A local parent branch moves only in a run's landing under the parent lock, and a verb-side fast-forward would need a new setting for the hub's gate.
  The saving here is the review, not the landing.
  A true fast-forward of a beam only behind its parent is left as follow-up work.
- The conflict check uses the existing `ParentConflicts` dependency, so no new git code is added.

## To check by hand

- Run `lym beam merge-parent` on a beam only behind its parent, and on a clean merge; neither filing was run end to end.
  Expect a task whose code-review budget is 0 and a result with `code_review: false`.
- Run it on a conflicting beam; expect the budget of one round or the hub's and `code_review: true`.

## Merge danger

**Door:** two-way
**Blast radius:** beamcli
