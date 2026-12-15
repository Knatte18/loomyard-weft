# Commit board writes under their lock, and leftovers ahead of a pull

A board write through the board's write section (`SetRunStatus`, `SetStatus`, upserts, merges, renames and the other section writes) saved `board.json` and rendered the board files, then committed nothing.
The background pusher committed them as `board sync` minutes later, and only when its spawn succeeded and no pause held it.
Every render rewrites the README's timestamp and age columns, so the Bolt checkout stayed dirty in that window.
A landing's done mark goes through `Bolt.PullThenCommitWritten`, whose pull refused that dirty checkout,
so the landing failed until someone committed the renders by hand.

## What changes

- **The write section commits its own files.**
  `boardCriticalSectionRollingBack` now commits, still under the board write lock, every uncommitted file the board claims:
  the entry store, overview files, the view data and page, design files, decision records and raddle store files.
  The board's replayer (`FabricReplay.Claims`) decides that set, so the write never sweeps up files other writers of the Bolt checkout own.
  A failed commit is logged and fails no write, as a failed render already is, since `board.json` holds the write.
- **A Bolt pull commits leftover board files first.**
  `BoltPullRule` gains a step under the locks, after the upstream is read and before the sides:
  it reads the uncommitted files a registered Bolt replayer claims (`FieldBoltLeftover`)
  and commits them with an `ActionCommit` of `StoreBolt`, run by a new `runCommit` case through `CommitPathsHeld`.
  A write that ended between its render and its commit then no longer makes `Pull` or `PullThenCommitWritten` refuse the board as dirty.
  A failed leftover commit ends the pull with that error.
- `Bolt.UncommittedFiles` lists the checkout's uncommitted files for a writer that commits its own under the lock.

## Design decisions

- **The background pusher still commits.**
  The requirement asked for a pusher that only pushes.
  Other writers of the Bolt checkout still rely on the pusher to commit their files:
  the agent-instructions writer starts it after writing its files,
  and the tender starts it whenever the checkout holds uncommitted changes.
  `PusherSync` therefore keeps its commit, but no board write depends on it anymore.
  The requirement itself, that the Bolt checkout never holds uncommitted renders a later write trips on, is met by the two changes above.
- The leftover set is what registered replayers claim, not the render manifest.
  Fabric then needs no knowledge of the board's file names, and the event record's files are covered the same way.

## Tests

- `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` (boardengine, tier 1) writes the board, moves origin from a second clone, then sets a done mark through `SetStatusPushed`.
  It asserts that origin holds the done status and that no board file is left uncommitted.
  One row comes after a run status write.
  The other comes after a `board.json` left uncommitted, as by a write that ended before its commit.
  Both rows fail on the parent's code with the dirty refusal.
- `TestBoltAndHubPullFlows` (fabriccore, tier 0) gains rows for the leftover read, its commit, a failed commit and an unreadable leftover, both in the flow and in the verdict.

## Merge danger

**Door:** two-way
**Blast radius:** board
