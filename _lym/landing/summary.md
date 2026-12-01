# List creel's strands with one tmux listing of the hub's server

`creel daemon` lists the hub's strands every 1 to 8 s while mail is pending, and again on every 30 to 50 s sweep.
Each listing read every worktree's reed status to learn whether that worktree's strands were live.
For a worktree whose session runs, a status read makes at least four tmux calls:
`has-session`, the session's pane-to-window listing that finds the strands window, the listing of that window, and the session-wide pane listing.
A hub with many worktrees therefore started many short tmux processes on every listing.
`docs/research/hub-services-cpu-profile.md` measured the busy hub's daemon at about 10 % of a CPU, two thirds of it in child processes.

## What changes

- **`reedengine.Engine.ListServerPanes`** (`internal/reedengine/serverpanes.go`) lists every pane in every session on the hub's tmux server with one `list-panes -a` call.
  `ServerPanes.SessionStrands` takes a worktree's session name and reed state and reports each strand's liveness and pane pid,
  using the same rules as `Status`:
  - It finds the strands window from the recorded shell pane first, then from the `@lym_strands` marker, then from the session's current window.
  - An own-window strand's pane counts as present anywhere in its session.
  - A dead pane reads not live.
  - A pane whose shell has been in the foreground past the launch grace reads not live, through the same `engineAliveIDSet` predicate.

  A server that is not running, or one that holds no session (tmux answers `no current target`), lists no pane and returns no error.
- **`creelcli`'s hub delivery** (`internal/creelcli/delivery.go`) now lists the server once per `Strands` call.
  It takes the listing at the first worktree that persists a strand and reuses it for every later worktree.
  A hub whose worktrees persist no strand lists no server.
  The delivery no longer calls `Status` from `Strands`, so `worktreeOps` loses its `Status` method.
  A new `wireReed` builds the reed engine that both the listing and `wireShuttle` use.
- **Recorded tmux scenarios** (`internal/testkit/tmuxrec`): every scenario step now takes the server listing as well as the status read,
  and both the replay test and the real-tmux test check that the two report the same liveness for every strand.
  The four recordings were regenerated over tmux 3.6 with the recording command they name.
  Besides the new `list-panes -a` calls, their diffs hold new server timestamps and the window name `bash` where the old recordings had `tmux`, both from the machine that recorded them.
  The creel integration tests in `loomcli` and `battencli` replay `session-not-started`, which now answers the daemon's listing.

## Design decisions

- The listing is taken lazily, at the first worktree that persists a strand.
  This keeps a hub with no strands free of tmux calls, as it was before.
- A listing failure is reported through `worktreeStepError` against the worktree that triggered the listing.
  It is skipped when that worktree's directory is gone and fails the call otherwise, the same as the old status failure.
- The old skip-log rows that removed a worktree during its wire or status step are dropped:
  `Strands` no longer wires a worktree or reads its status, and the listing is taken at the first worktree that persists a strand, so there is no per-worktree step left to interrupt.
- Delivery, idle probes, sends, commands and interrupts still wire the strand's own worktree for each call.
  This change covers the listing only.

## Tests

- `internal/reedengine/serverpanes_test.go` covers the following:
  - the liveness and pane pid of strands in the strands window, in another window, in an own window, with a dead pane, with a shell-only pane, with an engine in the foreground, in another session, and with no pane;
  - each way the strands window is found;
  - a server that is not running, an absent socket, a server with no session, and another listing failure.
- `internal/creelcli/delivery_test.go` checks the following:
  - two worktrees with strands share one listing;
  - a hub with no persisted strand lists no server;
  - a strand the listing lacks reads dormant;
  - a listing failure names the worktree.

## Merge danger

**Door:** two-way
**Blast radius:** creel
