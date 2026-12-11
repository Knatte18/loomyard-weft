---
round: 2
focus:
  - "internal/reedengine/serverlock.go, endSessionAndEmptyServerLocked: when the session listing after Down's kill-session fails with an error IsNoServer (overlay.go) does not match, such as tmux's `server exited unexpectedly` or `lost server` from a server exiting after its last session went away, or any listing error on Windows, does Down still run the discover stop, ensureServerGone and socket removal, and does it report DownResult.EndedServer correctly? Check that the rule agrees with doc.go's statement that no CLI exit code is trusted as a death signal, and with the docs on DownResult.EndedServer (lifecycle.go) and doc.go that describe the listing rule."
  - "internal/reedengine/serverlock_test.go, the test of ensureServerAndSessionLocked holding the hub server lock (reed-server.lock in Geometry.LogsDir): settle whether any test fails if the lock is released before spawnSession sends new-session, given that the commit message claims the lock covers a session boot from its session check through its spawn."
---

Both entries name the paths where a sibling session could be killed, or a server left running, despite the new hub-wide server lock.
