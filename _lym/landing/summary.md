# Commit board renders under the write lock, not in the pusher

A board write saved `board.json`, rendered the output files, and only started the board pusher.
The pusher commits no sooner than its interval since its last attempt (1 to 5 minutes), yields to a hub pause, and drops a failed spawn.
Every render rewrites the README timestamp and age columns, so the render files stayed dirty in the Bolt checkout until then.
A landing's done mark goes through `PullThenCommitWritten`, whose pull refuses a dirty Bolt, so it failed with "branch main is dirty against origin".

## What changes

- `boardCriticalSectionRollingBack` now commits, under the board write lock and before the event record is appended, every file of the board that holds an uncommitted change.
  The commit is named "board write" and covers only paths a registered Bolt replayer claims (`FabricReplay.Claims`).
  A failed commit is logged and fails no write, since `board.json` already holds the change; the next board write or sync commits the files.
  The commit is skipped under `BOARD_SKIP_GIT`.
- The Bolt pull (`BoltPullRule` in `internal/fabriccore`) gains a step under the locks, before it reads the sides:
  it commits the uncommitted files a registered replayer claims, through a new `ActionCommit` of `StoreBolt`.
  This covers a crash between a write's render and its commit.
  A board dirty with a file no replayer claims, or a diverged one, is still skipped.
  A failed leftover commit ends the pull with the commit's error.
- `fabricengine.Bolt` gains `UncommittedFiles`, and the new `FieldBoltLeftover` fact reads the claimed uncommitted files.
- The doc comments of `boardengine`, `fabriccore` and `fabricengine` describe the new order: lock, load, mutate, save, render, commit.

## Design decisions

- `Board.PusherSync` keeps committing what it finds dirty, so it is no longer the committer of board writes but stays the committer for Bolt writers outside the board write section: heddle, stencil seed, hub reconcile and tender.
  Dropping that commit would leave those writers' files uncommitted.
- The commit takes every claimed dirty file of the board, not only the paths the current write rendered, so a file an earlier write left behind is cleaned up too.
- The leftover commit in the pull reuses the pull's existing locks instead of taking new ones.

## Check by hand

- The commit step in the write section has no direct test.
  `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` covers it only through a run status write followed by a done mark, and checks the "board write" commit after `SetRunStatus`.
  No test covers a failed commit in the write section or the `BOARD_SKIP_GIT` skip.
- `PusherSync` still commits against the board entries it finds dirty.
  Confirm that remaining commit does not race a board write: both commit under the board write lock, which the diff does not show for the pusher's path.
- Run a landing against a Bolt whose `origin` moved after a run status write, as happened twice on 2026-12-15, and confirm the done mark reaches origin with no hand commit.

## Merge danger

**Door:** two-way
**Blast radius:** board
