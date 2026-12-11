```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes.

**Cases traced**
- `endSessionByNameVia`, lock acquire fails (`MkdirAll` or flock error): returns `(false, err)` before any tmux call and kills nothing. The caller `endReedSession` passes the error on. Correct.
- `endSessionByNameVia`, `has-session` exits 1 because no server runs or the session is absent: the deferred `Release` frees the lock and the call returns `(false, nil)`. Correct.
- `endSessionByNameVia`, `has-session` fails with another error: the lock is released and the call returns `(false, err)`. Correct; `TestEndSessionByName_HasSessionFailureIsAnError` pins it.
- `endSessionByNameVia`, session present, listing empty: `kill-server` runs, then the socket file is removed. The return is `(true, killErr)`. Correct.
- `endSessionByNameVia`, session present, listing names a sibling: no `kill-server`. Correct.
- `endSessionByNameVia`, listing fails with `IsNoServer` text ("no server running on"): `kill-server` runs, which is harmless. Correct.
- `endSessionByNameVia`, listing fails with other text:
  - scan returns nil pids: kill. Correct.
  - scan returns pids: Warn, server left up. Correct.
  - scan fails: Warn, server left up. Correct.
- `endSessionByNameVia`, last session killed and the server exits on its own, the listing racing that exit with varied text: the scan decides. A server still matched by `/proc` cmdline is left alone and no socket-file removal runs. That matches `Down`'s rule, and tmux replaces a stale socket on its next start. Correct.
- `endSessionByNameVia`, `reapSessionVia` waiting on pane children under the lock: the wait is bounded by `reapExitTimeout`, then SIGKILL. A pane child blocked on the server lock is killed when the timeout ends, so it cannot deadlock. Correct; the stall length belongs to the handler's design review.
- `endSessionByNameVia`, lock order: the gone-worktree path in `endReedSession` builds no engine and holds no op lock. The server lock is non-reentrant, and nothing inside the span takes it again: `reapSessionVia` takes no lock. Correct.
- `EndSessionByName`, throwaway `Engine`:
  - Linux `socketProcesses` reads `cfg.Tmux` and `geom.SocketKey`, through `Socket()`; both are set.
  - Windows reads `cfg.Shell`, `cfg.Tmux` and `Socket()`; all are set.
  - Correct.
- `noReedSessionLeftLocked`, `err == nil` with whitespace-only output: `TrimSpace` gives "", so it returns true. Correct.
- `noReedSessionLeftLocked`, Windows argv lists every session unfiltered: behaviour unchanged. Correct.
- `noReedSessionLeftLocked`, `scanSocket` returns `(nil, nil)` versus `([]int{}, nil)`: `len == 0` either way, so it returns true. Correct.
- `acquireServerLockIn`, dir missing: `MkdirAll` creates it, then the flock is taken. Correct.
- `acquireServerLockIn`, `MkdirAll` fails: wrapped error `create &lt;dir&gt;: ...`. Correct.
- `Engine.socketScan`: the seam when set, else `socketProcesses`, the same choice the inlined code made. Correct.
- `endSessionAndEmptyServerLocked`, refactored: every listing outcome reaches the same branch as before the change, including `ServerExitsDuringTheListing` with an empty scan, which ends the server. The discover stop is written only when the server is ended. Correct.
- `endServerWithoutReedSessionLocked`, listing fails while the refused boot's own server holds the socket: the scan finds the server, so it logs a Warn and returns with no kill. The server can then outlive the refusal, but that is the rule the goal asks for. The refusal error is still returned by `guardBootSessionLocked`. Correct.
- `endServerWithoutReedSessionLocked`, listing empty: `display-message` reads the pid, then `kill-server` and `ensureServerGoneLocked` run. Behaviour unchanged. Correct.
- `TestEndSessionByName_EndsTheServerOnlyWhenNoSessionCanRemain`, per row:
  - The flock is per open file description, so `serverLockHeld` sees the held lock from the same process.
  - `unlocked` is local to each subtest.
  - `removeSocketFileOnceGone` on a missing socket path returns at once.
  - Each process and scan-fail row fails if the rule is removed. The `unlocked` assertion fails if the lock is removed.
  - Correct.
- `tmuxconf_test.go` gone-session rows: the seam is assigned before the call. `kill-server` is counted only on the `wantServerEnded` rows. Correct.

**Findings**
None. Every branch I traced gave the correct result and passed every error on or logged it as intended.

Out of my lens, noted only: the `EndSessionByName` doc line "An absent session returns (false, nil) and touches nothing" is no longer exact, since the lock dir and file are now created first. That belongs to the affected-set lens and the handler.

**Tool calls**
1. Read `IsNoServer` and `removeSocketFileOnceGone` in `internal/reedengine/overlay.go` and `internal/reedengine/socketfile.go`. My context lacked their bodies, which decide the no-server branch and the socket-file wait.

No throwaway repositories created.
