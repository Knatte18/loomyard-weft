# Count only redone edits toward an edit loop, never an undo

The edit-loop watch in `internal/shuttleengine/editloop.go` sent its notice to the parent for fix sessions that were making progress.
The creel journals hold 18 such notices between 2026-12-04 and 2026-12-11.
Every one names the fix session itself, never a subagent and never a writer, and every one reports exactly 3 repeats, the default `shuttle.edit_loop_edits`.

## Cause

The fix step's red-check rule (`contracts/stencils/burler/burler-step-fix.md`) has the fixer break the code a test covers, run the test, and restore the code by editing it back.
The watch counted every edit whose content hash matched an earlier edit's in the window as a repeat.
So each restore counted, and three checked tests covering one file reached the count.
Walking a run of edits back one by one counted the same way.

## Change

- `editLoopWatch.fold` now keeps each agent's edits of a file as a path of contents and a set of undone contents.
  An edit back to content still on the path undoes the edits since that content: they move to the undone set and the edit counts nothing.
  Only an edit that leaves the file with undone content, redoing it, is a repeat.
  A loop that keeps undoing and redoing one change is still caught, once per redo, and the window applies to the undone set as to the path.
- The notice now says the agent edited the file back to content it had undone, and calls the pattern a loop that undoes and redoes its own edits.
- The comments on `Config.EditLoopEdits` and in `template.yaml`, and the notice passage in `docs/overview.md`, state the new rule.
- `docs/research/edit-loop-notice-fires-on-fixers.md` records the study behind the fix: the 18 notices, the red-check cause, and the causes ruled out.
  Several lens fixers editing one file count apart, since the watch keys its count by agent.
  Edits batched in one message each hash their own result.

## Tests

`TestWait_EditLoopNotice` gains two rows that notify under the old rule and not under the new one:
a break restored after each of three test checks, and four edits walked back one by one.
The existing rows move to the new rule.
A two-content flip now needs six edits to reach the test's count of 2, where four did before.
The rows on separate agents and separate files now interleave a six-edit flip, so they would notify if the counts merged.
The window rows now drop undone content and a repeat that would otherwise complete a loop.

## Design decisions

- Only redos count, rather than a higher count for fix rows.
  A higher count for fixers would delay a real fixer loop and still fire for a fixer that red-checks more tests in one file.
  It would also leave the walk-back false positive in every role.
- The default count of 3 and the key's name stay.
  The value still means how many repeats make a loop: what changed is which edits are repeats.
  No config reinterpretation ships, since no hub's tuned value changes meaning.
- A break whose first edit of the file is the break itself, so the content before it was never recorded, still counts a redo when the same break is repeated.
  Four tests red-checked by the same first-edit break of one file would reach the default count.
  That is rarer than the case fixed, and the edit hook does not record the content before an edit.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
