---
round: 1
focus:
  - "Server-ending paths in internal/reedengine (stopserver.go, tmuxconf.go around the kill-server and ensureServerGoneLocked calls, overlay.go around its kill-server, the stale-holder and zombie reaps in lifecycle.go): which of them can end the shared socket while a sibling worktree boots or lives, which run under the new server lock, and does the answer key require any of the rest to?"
  - "Session-creating and boot paths against the lock span: does every path that creates a session on the hub's server hold the server lock from its check through the point the session exists? Can anything inside that span (BootArea, revival, anything called under the defer in ensureServerAndSessionLocked) take the same non-reentrant lock or an op lock and block?"
  - "Down in lifecycle.go: serverPID and panePIDs are read before the server lock is acquired, and the wait for it may span a sibling's whole boot. Are those values still safe to spend afterwards, including in ensureServerGoneLocked? What does a failed acquireServerLock leave undone?"
  - "endSessionAndEmptyServerLocked and IsNoServer (overlay.go): which tmux and psmux listing failures now leave the server up, including a holder that never answers? Do the comments, doc.go, DownResult.EndedServer and the callers of Down agree with that behavior?"
  - "Server lock identity: does Geometry.LogsDir name one directory for every engine that shares a socket (hubgeom, standalonegeom, area hubs, test kits)? Can any log sweep, prune or teardown remove reed-server.lock or its directory while it is held?"
  - "Tests: the removed TestDown_WritesTheDiscoverStopWhenTheSessionListingFails in lifecycle_test.go against the new rows in lifecycleplan_test.go (is every assertion it made still pinned somewhere?), and whether serverlock_test.go checks the boot's lock through the spawn as the commit message describes it."
---

Seeded from the decision record and the single commit in range (fcdc82ccf).
The record holds only a Goal section, with no rulings.
