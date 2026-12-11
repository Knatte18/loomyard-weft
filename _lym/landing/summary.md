# Lock and guard every end of the shared tmux server

Every worktree of a hub shares one tmux server.
`Down` already ends that server only while holding the hub-wide server lock, and only after a listing rule.
Two other paths that end the server applied neither.

- `EndSessionByName`, which pair teardown calls once a worktree is gone, took no lock.
  A sibling worktree booting its session between this path's session listing and its `kill-server` lost that session.
  It also ran `kill-server` on any failed `list-sessions`, so a transient listing error ended every live sibling session.
- `endServerWithoutReedSessionLocked`, which runs when the operator's tmux config ends a booting session, already runs under the boot's server lock.
  It still treated any listing error as "no session left".

## What changes

- The listing rule moves out of `endSessionAndEmptyServerLocked` into `noReedSessionLeftLocked` in `internal/reedengine/serverlock.go`.
  An empty listing or an `IsNoServer` error means no session is left.
  Any other listing error scans the socket's processes.
  The server ends only when that scan finds none.
  A found process or a failed scan leaves the server up and logs a Warn.
  `Down`, `endSessionByNameVia` and `endServerWithoutReedSessionLocked` all call it.
- `EndSessionByName` takes a new `serverLockDir` argument, the hub logs directory where `reed-server.lock` lives.
  It holds that lock from its `has-session` check through the server teardown.
  Pair teardown passes `fabriclayout.HubLogsDir(prime.HubPath)`, the directory `hubgeom.ReedGeometry` gives every engine as `LogsDir`.
  The lock file sits under the hub, not under the gone worktree, so taking it recreates nothing the worktree held.
- `acquireServerLock` now delegates to `acquireServerLockIn(dir)`, which the engine-less path also calls.
  `EndSessionByName` scans the socket through a throwaway `Engine` that carries only the tmux path, shell and socket key the scan reads.

## Design decisions

- The lock covers the session check, the reap and the teardown together.
  That is the same span `Down` holds it across, so one rule orders every server teardown against a boot.
  `EndSessionByName` holds no op lock, so taking the server lock alone cannot invert the op-lock-then-server-lock order.

## Tests

- `TestEndSessionByName_EndsTheServerOnlyWhenNoSessionCanRemain` (tier 0) drives `endSessionByNameVia` over the fake tmux.
  It covers each listing outcome and checks that every tmux call from the session check through `kill-server` holds the server lock.
  The rows for a failed listing with a process on the socket, and with a failed scan, fail on the old code.
- The vanished-boot-session table in `tmuxconf_test.go` gains the same failed-listing rows for `endServerWithoutReedSessionLocked`.
- The tier 2 `TestEndSessionByName` passes the real socket scan and the engine's logs directory.

## Merge danger

**Door:** two-way
**Blast radius:** reed
