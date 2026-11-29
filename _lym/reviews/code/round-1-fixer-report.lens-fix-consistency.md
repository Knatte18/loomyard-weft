```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surrounding text.

1. **MEDIUM**: `internal/boardengine/queue.go`, the `MoveInQueue` doc comment, left unchanged beside the new `queueStamps` behaviour.
   - The comment says the move writes only "the moved task's, and that of each later task the move would otherwise leave tied with or ahead of the one before it".
   - `queueStamps` now also stamps undated tasks ahead of the moved one (`if i < at { ... stamps[t.Slug] = times[i] }`).
   - The new test `AMoveAfterAnUndatedTaskStampsTheUndatedAheadOfIt` asserts that `u1`, which is ahead, gets stamped.

2. **LOW**: `_lym/landing/summary.md`, the "Moving a task" bullet, is the same omission.
   - It says "The move rewrites release stamps only" and then lists only the moved task and "Each later task".
   - It says nothing about stamping undated tasks ahead of the moved one.

3. **LOW**: `_lym/landing/summary.md`, the "Tests" section, was not updated for the rows the fix added.
   - The `TestReleaseStamp` entry stops at "done and reopen" plus the payload refusal. The test now also covers a merge into the same slug, a rename and a Sketch's promote.
   - The `TestQueueOrderAndPositions` entry lists the order rules without "undated last".
   - The `TestMoveInQueue` entry omits the beam queue and undated-move cases.
   - The new replay rows for `released` are not listed at all.

Everything else I checked agrees: the guard wording (command Long, `boardengine` doc, summary design decision, board skill, orch role), the undated-last order (`QueueOrder`, `compareQueued`, `doc.go`, summary) and the merge-keeps-stamp statements.

Tool calls:
- `git grep` for queue statements with an `_lym` exclusion pathspec: it failed on the pathspec and read nothing.
- Read `_lym/landing/summary.md` whole and grepped `contracts/orchrole` and `boardengine/doc.go`: my context held only edited spans of the summary and part of the orch role.
- `git grep` for queue, guard and order statements across Go, Markdown and YAML: my context did not cover the other packages' twins.
