# reed: lock the hub's shared tmux server across Down and session boots

Every worktree of a hub shares one tmux server, but `Down` held only its worktree's op lock.
After killing its own session, `Down` listed the server's sessions and ran `kill-server` when the listing was empty or failed.
Nothing ordered that check against a sibling worktree booting its session,
so a sibling's fresh session could die during the teardown wait,
and a transient `list-sessions` error killed live sibling sessions too.
The doc comment on `Down` also claimed it never kills the server, which the code contradicted.

## What changes

- A hub-wide server lock, `reed-server.lock` in `Geometry.LogsDir`, is added in `internal/reedengine/serverlock.go`.
  `ensureServerAndSessionLocked` holds it from its session check through the spawn of the new session.
  `Down` holds it across its `kill-session`, the session listing and the `kill-server` the listing decides.
  A boot can no longer land between `Down`'s check that no session is left and the server's end.
- `Down`'s session teardown moves into `endSessionAndEmptyServerLocked`, with a new rule for a failed listing:
  - an empty listing, or an error `IsNoServer` recognises, ends the server as before;
  - any other listing error scans the OS process table for processes on the socket:
    no process ends the server, a process leaves the server up with a Warn,
    and a failed scan also leaves the server up with a Warn.
- `socketProcesses() ([]int, error)` is added on Linux and Windows so a failed scan is told apart from a free socket.
  `serverProcessesOnSocket` wraps it, so its other callers are unchanged.
- The doc comments on `Down`, `DownResult.EndedServer`, `Geometry.LogsDir` and the package doc state the new lock and listing rule.

## Design decisions

- The process table, not the listing's error text, decides a failed listing.
  tmux exits by itself once `Down` kills the last session,
  and a listing that races that exit fails with text such as `server exited unexpectedly` or `lost server`, which `IsNoServer` does not match.
  On Windows no CLI error reliably signals a missing server.
  Deciding by the error text alone would skip the discover stop and the server wait on that race.
- The server lock is taken only while the op lock is held, never the other way round, and is non-reentrant.
- `Down` reads `serverPID` and the pane pids before waiting for the server lock.
  A stale `serverPID` is used only on the teardown branch,
  as the bounded wait after `kill-server` and before the socket is scanned for leftover processes.
  When the lock cannot be taken, `Down` returns the error before killing its session.

## Tests

- `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer` gains rows for a no-server listing error,
  a failed listing with a process on the socket, a server exiting during the listing, and a failed listing plus a failed scan.
  Every row also asserts that `kill-session`, `list-sessions` and `kill-server` run under the server lock.
  The removed `TestDown_WritesTheDiscoverStopWhenTheSessionListingFails` is covered by the no-server row.
- `TestEnsureServerAndSession_HoldsTheServerLockFromItsSessionCheckThroughItsSpawn` in `serverlock_test.go` pins that a boot's `has-session` and `new-session` both run under the lock.

## To check by hand

- `Down`'s listing rule against the server that exits after `Down` kills the last session (`internal/reedengine/serverlock.go`, `endSessionAndEmptyServerLocked`):
  confirm a listing that fails with `server exited unexpectedly` or `lost server` and no process on the socket ends the server and writes the discover stop,
  and that the same on Windows is decided by the process query.
  A server still exiting when the scan runs is left up, so that race is narrowed, not closed.
- The boot's lock test (`internal/reedengine/serverlock_test.go`): confirm it reaches the spawn,
  so a change that released the lock before `spawnSession` would fail it.
- `EndSessionByName` (`internal/reedengine/overlay.go`) still ends the server on any listing error and takes no server lock.
  This change leaves it as it was.
- No test runs two worktrees against one real tmux server; the race is pinned only through the fake tmux.

## Merge danger

**Door:** two-way
**Blast radius:** reed
