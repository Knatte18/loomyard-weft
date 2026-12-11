# Guard the empty-server teardowns of the shared tmux server

Every worktree of a hub shares one tmux server.
`Down` already ends that server only while holding the hub-wide server lock, and only after a listing rule.
Two other paths that end the server once no session is left did not follow it.

- `EndSessionByName`, which pair teardown calls once a worktree is gone, took no lock.
  A sibling worktree booting its session between this path's session listing and its `kill-server` could lose that session.
  It also ran `kill-server` on any failed `list-sessions`, so a transient listing error ended every live sibling session.
- `endServerWithoutReedSessionLocked`, which runs when the operator's tmux config ends a booting session,
  already ran under the boot's server lock, but treated any listing error as "no session left".

## What changes

- The listing rule moves out of `endSessionAndEmptyServerLocked` into `noReedSessionLeftLocked`
  in `internal/reedengine/serverlock.go`, and all three paths call it.
  An empty listing or an `IsNoServer` error ends the server.
  Any other listing error scans the socket's processes, and the server ends only when that scan finds none.
  A found process or a failed scan leaves the server up and logs a Warn.
- `EndSessionByName` takes a new `serverLockDir` argument, the hub logs directory that holds `reed-server.lock`.
  Pair teardown passes `fabriclayout.HubLogsDir(prime.HubPath)`, the same directory an engine built from the hub's geometry gets as `LogsDir`.
  Pair teardown can therefore block while a sibling boot holds the lock.

## Design decisions

- `EndSessionByName` holds the server lock from its `has-session` check through the server teardown,
  so no sibling boot lands between the listing and the `kill-server` it decides.
- It waits for the ended session's pane processes only after releasing the lock, as `Down` does.
  To allow that, the session reap is split into `killSessionForReap` and `waitForReapedPanes`.
- It still takes no lock of the gone worktree.
  The server lock lives under the hub, so taking it does not recreate the worktree's `.lym` directory.
  Holding no op lock, it cannot invert the op-lock-then-server-lock order.

## Tests

- `TestEndSessionByName_EndsTheServerOnlyWhenNoSessionCanRemain` covers each listing outcome over the fake tmux,
  and checks that the tmux calls from the session check through `kill-server` hold the server lock.
- The refused-boot table in `tmuxconf_test.go` gains the failed-listing cases.

## To check by hand

- That the server lock is released before the pane-process wait,
  in `endSessionByNameVia` (`internal/reedengine/overlay.go`):
  `serverLock.Release()` precedes `waitForReapedPanes`, but no test pins that order.

## Merge danger

**Door:** two-way
**Blast radius:** hub
