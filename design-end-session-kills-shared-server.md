# Pair teardown and a refused boot end the shared tmux server on an unlocked or failed listing

`end-session-kills-shared-server` · Note · bug

`internal/reedengine/overlay.go` `endSessionByNameVia`, which pair teardown calls, ends a session by name, lists the server and runs `kill-server` on an empty or failed listing. It takes no lock, so a sibling worktree booting its session at that moment loses it, and a transient listing error ends every live sibling. `internal/reedengine/tmuxconf.go` `endServerWithoutReedSessionLocked` runs under a boot (so under the hub server lock) but still treats any listing error as no session.

The reed-down-kills-shared-server fix gave `Down` the hub server lock (`acquireServerLock`, a file in `Geometry.LogsDir`) and ends the server on a listing error only when `IsNoServer` holds. Apply the same two rules here: `EndSessionByName` has no Geometry, so its caller needs to hand it the hub logs dir or the lock path.