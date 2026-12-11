# Close a board slug path escape and four board write and server faults

Five board faults found in review of the code, each fixed at its source with a test that fails without the fix.

## A slug that names a file outside the board directory

A note's slug, like a rename target, was checked only for its length and the root reservation,
and the board joins every slug into file paths.
A note slug such as `a/../../README` made the removal of the note delete `README.md` in the directory above the board,
and a rename to such a slug moved a decision record there.

`ValidateEntrySlug`, which every new entry passes whatever its kind, now refuses a slug holding `/`, `\` or `..`.
Rename targets and patches that move an entry to a new slug meet the same rule.
An entry a board already stores under such a slug keeps taking writes,
and `followDecisionRecords` moves or removes no decision record for it.

## A board write whose render fails reported failure after saving

The write section saved `board.json` and moved or removed decision records before it rendered.
A render error was then returned for a write that had landed, so a retried create met "already exists" and a retried removal "not found".
The write section now renders the entries it is about to save, and checks every file name the render produces, before the save.
It refuses the write with nothing written when either fails.

## The board replay skipped the removal rule

The replay header said each replayed change passes the board's own write checks,
but a replayed removal ran only the `depends_on` and run lock checks.
Removing a project with open members, or a member that a project's `order` or another entry's `ahead_of` names,
landed on origin's board with those references left standing.
A replayed removal is now refused while an open entry names the removed project,
and one that lands drops the removed slug from every `ahead_of` and `order`.
A replayed add meets the slug rule.
The replay's header and the package doc now name the checks the replay runs.

## The board server answered 422 for a write that landed

After a page write the server re-read the board to answer the entry,
and it answered 422 when that read failed or the view listed the entry apart from its entries, as it does a project.
A write that landed now answers 200: with the entry, or with a `warning` in its place.
The page applies an entry only when the answer carries one, and the next board read brings the rest.

## `boardserve.Run` released its lock before draining, and waited without bound

At exit `Run` released its lock before draining, and returned at once when the release failed, skipping the drain and the shutdown.
`Shutdown` waited with no deadline, and the server had no read timeout,
so one authorized request that stalled while sending its body kept `Run` from returning.
`Run` now drains and shuts down first, and releases the lock only once the requests in flight have ended.
A failed release is joined to its result.
`Options.ShutdownBound` bounds the shutdown wait, after which the open connections are closed.
`Options.ReadBound` bounds a request's read.
The serve verb passes `DefaultShutdownBound` (30 seconds) and `DefaultReadBound` (one minute).

## Design decisions

- The slug fix is the no-separator, no-`..` rule, applied to every kind, not the pair slug grammar applied to notes.
  The pair slug grammar stays on task and project slugs only, as before.
- The render failure is fixed by checking the render before the save, not by reporting a saved write as a success with a warning.
  A file write that fails after the save, such as on a full disk, still returns an error.
- The replay runs the project removal rule only on a removal, not the project and order rules on every add and change.
  Changes replay one at a time in file order, so a project's `order` can name a member whose `project` change comes later in the same commit.
  The promotion, park, task-creation and raddle store rules stay a direct write's alone, as the package doc already said.
- The server keeps its lock until its requests end, so the lifecycle test of a write in flight now expects the lock to stay held until that write ends.
  It used to expect the lock released while the write was blocked.
- `DefaultReadBound` stays above `DefaultPollBound`: a request's read deadline keeps running while its long poll waits,
  so a shorter read bound would end long polls early.

## Merge danger

**Door:** two-way
**Blast radius:** board
