# reed: order Down's shared tmux server teardown against sibling boots

`Engine.Down` used to kill its own session, list the server's sessions, and then run `kill-server` and force-kill every tmux process on the socket whenever the listing was empty or failed.
Every worktree of a hub shares that socket, but the op lock `Down` held is per worktree.
Nothing ordered the check against a sibling worktree booting its session, so the sibling's fresh session could die with the server during the teardown wait of up to 15 seconds.
A transient listing error ended live sibling sessions too.
The doc comment on `Down` said it never kills the server, which the code contradicted.

## What changes

- A hub-wide **server lock**, `reed-server.lock` in `Geometry.LogsDir` (the hub's shared tmux log directory), comes with `acquireServerLock` in the new `internal/reedengine/serverlock.go`.
- `Down` holds the server lock from its `kill-session` through the listing, `kill-server` and the wait for the server to go.
  It takes and releases the lock around `endSessionAndEmptyServerLocked`, the session and server teardown it now calls, which moved out of `lifecycle.go`.
  The pane-child reap stays outside the lock, since it can wait 15 seconds on this session's processes alone.
- `ensureServerAndSessionLocked` takes the server lock after its pre-tmux validation and capability probe, and holds it through its session check, stale-socket reap and spawn.
  A boot that returns early for revival releases the lock before the earlier worktrees revive, so no in-process acquisition nests.
- A listing error ends the server only when `IsNoServer` holds: no server is running, or the socket is absent.
  Any other listing error is logged at Warn and leaves the server up.
  An empty listing still ends the server as before.
- Doc comments on `Down` and `DownResult.EndedServer`, `Geometry.LogsDir` and the package doc's invariants and `BootArea` passage now describe the lock and the new listing rule.
- `lifecycle.go` shrinks, and its file-length ratchet entry drops to match.

## Design decisions

- **Lock order.** The server lock is taken only while the op lock is held, never the other way round.
  Both `Down` and a boot take the op lock of their own worktree first, so no cycle forms.
  The lock is a non-reentrant file lock, and no path that holds it calls another engine's boot or `Down`.
- **Lock location.** `Geometry.LogsDir` is already the hub-wide directory the shared server writes to, with one per hub in hub mode and one per state directory in standalone mode, matching the socket's scope.
  So no new Geometry field and no wiring change was needed.
  The log prune only touches `tmux-*.log` names, so it never removes the lock file.
- **No-server listing still tears down.** Without this case, a `Down` that killed the last session, after which tmux exits by itself, would no longer write the watchdog's discover stop.
  `IsNoServer` already tells that case apart from a failure on a live server.
- **Out of scope, filed as a note.** `EndSessionByName`, which pair teardown uses, runs the same unlocked empty-or-failed check before `kill-server`.
  `endServerWithoutReedSessionLocked`, which now runs under the boot's server lock, still treats any listing error as no session.
  Both are left as they were and recorded as a follow-up.

## Tests

- `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer` gains two rows.
  `NoServerAnswersTheListing` expects the server ended and the discover stop written.
  `ListingFails` expects no `kill-server` and no stop.
  Every row now asserts that `kill-session`, `list-sessions` and `kill-server` each ran while the server lock was held.
  The standalone test of a failing listing is folded into the first row, with tmux's real no-server text in place of a bare error.
- `TestEnsureServerAndSession_HoldsTheServerLockWhileItChecksForItsSession` asserts that every session check a boot makes before its spawn runs under the server lock.
- Both tests fail on the previous code: there `Down` tore the server down on any listing error and neither path took the lock.

## Merge danger

**Door:** two-way
**Blast radius:** reed
