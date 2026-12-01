# List creel's strands with one tmux listing of the hub's server

`creel daemon` lists the hub's strands every 1 to 8 s while mail is pending, and again on every 30 to 50 s sweep.
Each listing read the reed status of every worktree that persists a strand, which takes several tmux calls per worktree.
It now takes one `tmux list-panes -a` of the hub's server and reads every worktree's liveness from it.

`docs/research/hub-services-cpu-profile.md` is the motivation:
it measured the busy hub's daemon at about 10 % of a CPU, two thirds of it in child processes.
The daemon's CPU has not been measured with this change.

## What changes

- **`reedengine.Engine.ListServerPanes`** (`internal/reedengine/serverpanes.go`) lists every pane of every session on the server.
  `ServerPanes.SessionStrands` takes a worktree's session name and reed state,
  and reports each strand's liveness and pane pid.
  A server that is not running, or holds no session, lists no pane and returns no error.
- **The hub delivery** (`internal/creelcli/delivery.go`) takes that listing once per `Strands` call,
  at the first worktree that persists a strand, and reuses it for the later ones.
  A hub whose worktrees persist no strand lists no server.
  `worktreeOps` loses its `Status` method.
  Idle probes, sends, commands and interrupts still wire the strand's own worktree for each call.
- **Outside the daemon:** `creelcli.HubStrands` returns the same `Strands` listing,
  and the pane check in `internal/slackcli` reads it, so the changes here reach that check too.

## Design decisions

- `SessionStrands` repeats the liveness rules of `Status`:
  how the strands window is found, own-window panes, dead panes, and shell-only panes past the launch grace.
  It also ignores the pane ids `Status` would clear:
  those recorded against another incarnation of the session, and those the shell pane or an earlier strand already claims.
  The listing carries the session id, server pid and creation time for this, and the caller's state is not changed.
- One behavior differs from `Status`.
  `Status` refuses a state recorded against another session that still runs on the server,
  as after a worktree rename or a copied `.lym` directory, and that refusal failed the whole strand listing.
  The server listing has no such refusal,
  so `HubStrands` also returns a listing there, where the Slack pane check used to receive an error.
- The listing takes no reed op lock.
- A listing failure is reported against the worktree that triggered it.
  If that worktree's directory is gone, the worktree is skipped and a later one lists the server again;
  otherwise the call fails.

## Tests

- `internal/reedengine/serverpanes_test.go` covers the liveness rules, the parsing of the listing and the empty-server cases.
- The recorded tmux scenarios (`internal/testkit/tmuxrec`) take the server listing at each step beside the status read,
  and check that both report the same liveness for every strand.
  The stored recordings were regenerated.
- `internal/creelcli/delivery_test.go` answers tmux from those recordings instead of a stubbed status.
  This narrows two checks:
  - The tests that replay a recording skip on any OS but Linux, where the recordings were made.
  - The prime's strand in the two-worktree case now reads dormant instead of live with a pane pid,
    because each recording holds one session's panes.
- `internal/shuttleengine/claudeengine/sessionname_test.go` now clears `CLAUDE_CONFIG_DIR`.
  Without that, a test there fails in a session that sets the variable.

## To check by hand

- Directory-gone skip coverage in `TestHubDelivery_SkipsAWorktreeThatNoLongerResolves`
  (`internal/creelcli/delivery_test.go`):
  two rows, a directory removed while wiring and one removed between the resolve and the status read, are gone.
  One case, `ADirectoryRemovedWhileListingIsATeardownAtInfo`, covers removal during the listing in their place.
  Confirm that this is enough.
- The new tests in `internal/reedengine/serverpanes_test.go` type tmux's answers by hand into `fakeTmux`,
  although `pattern/PATTERN-test-stand-ins.md` says no change adds such a stand-in.
  Decide whether these rows should be recorded from real tmux instead.

## Merge danger

**Door:** two-way
**Blast radius:** hub
