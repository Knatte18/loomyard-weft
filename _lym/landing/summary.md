# Review a beam's merge-in task only when the parent merge conflicts

`lym beam merge-parent <slug>` filed one kind of task for every beam: a darn task whose Code-Review perch its run settings forced on for at least one round.
A beam only behind its parent, whose merge has nothing to settle or review, got that full task too.

The verb now reads whether merging the parent's tips into the beam's head stops on a conflict, through the `ParentConflicts` seam that `lym beam pr open` already uses.

- On a conflict it files the task as before: Code-Review budget at the hub's, at least one round, with a hard cap above it.
  The task body tells the perch to review the merge alone.
- On any other merge it files the same task with `loom.code.max_bounces` at 0, which turns the perch off.
  The body drops the perch's instructions.
  For a beam only behind its parent, the task's merge-in is a fast-forward, and its landing fast-forwards the beam branch.

The beam's own pull request reviews the merge again, so a clean merge needs no review of its own.
The verb's result gains `code_review`, which says whether the filed task's perch runs.
A failed conflict read is refused and names the verb to run again.

## Design decisions

- The beam branch is not fast-forwarded by the verb itself, and a beam only behind its parent still gets a task.
  The repository's landing rule lets a local parent branch move only in a run's landing step under the parent lock, and the beam branch is its members' parent.
  The light task keeps that rule: its landing does the fast-forward.
- The light task keeps the darn writer, which runs the merge-in and makes the gate pass on the merged tree.
  No new recipe or gate setting is added.

## Tests

`TestMergeParent` gains rows for a clean merge, which turns the perch off whatever the hub's budget, and for an unreadable conflict read.
Its existing filing rows split into conflicting rows, which keep the perch on and check its body line, and clean rows, which check the perch off.

## Merge danger

**Door:** two-way
**Blast radius:** beam
