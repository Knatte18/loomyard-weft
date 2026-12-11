# Refuse raddle task waits; warn on a board render failure after the save

Two fixes to the board's write section.

## A raddle task never waits

A raddle run only splits a decision record into tasks and reads the board as it stands, so it has nothing to wait for.
Raddle tasks still stood waiting on unrelated tasks, because the board accepted `depends_on` on them,
and the board skill and the autonomy Sketch notice told the orch to give every Sketch promotion its dependencies.

- `checkRaddleWaits` (`internal/boardengine/sketch.go`) runs in `boardCriticalSectionRollingBack` beside the other board-wide rules.
  It refuses a write that gives an open raddle task a `depends_on` slug the task did not already hold,
  so promote, `set-deps`, upsert and merge are all covered.
  The refusal names the way forward: give it no `depends_on`, and promote a Sketch whose note carries one with `"depends_on":[]`.
- The board skill, the `lym board promote` help, the orch role and the autonomy Sketch notice no longer ask for a Sketch's dependencies.
  The notice now says to promote the Sketch with no `depends_on`, since the parts its run files carry the waits.

## A render failure after the save is a saved write with a warning

`boardCriticalSectionRollingBack` checks the render and its file names before `store.Save`, but `RenderToDisk` writes the files after the save.
A disk failure there returned an error for a write that board.json and the decision records already held,
and a retry then failed with "already exists" or "not found".
Now the write returns its result, logs a warning naming `lym board rerender`, and still records its event and starts the sync.
The rollback hook passed in by `RewriteEntrySettings` still runs when `afterSave` fails, and no longer runs on a render failure.

## Design decisions

- The rule refuses only a wait the write adds.
  An open raddle task stored with a wait from before the rule is not refused on an unrelated write,
  such as a removal that strips one of its dependencies.
  Done raddle tasks are not checked.
- The orch role (`contracts/orchrole/orch-role.md`) told the orch to promote a Sketch with `depends_on` and to `set-deps` it while it waits.
  That text asked for the same wait, so it changes with the other two:
  the orch promotes with no `depends_on` once what the Sketch waits for has landed.
- The warning goes to the logger, which reaches stderr at default verbosity, so no write method's return type changes.

## Tests

- `TestDiscussedPromotion` (`internal/boardengine/sketch_test.go`): a Sketch promotion with `depends_on`, and `set-deps` on a raddle task, are refused.
  On the merge base the promotion was admitted with its dependency.
  The rows that pin promote's already-a-task `depends_on` handling now use a darn task, since a raddle task can no longer hold one.
- `TestRenderFailureAfterTheSaveKeepsTheWrite` (`internal/boardengine/board_test.go`) puts a directory where the README goes, so the render's file write fails after the save.
  The upsert returns its entry and the entry stays saved; on the merge base the upsert returned a render error.

## Merge danger

**Door:** two-way
**Blast radius:** board
