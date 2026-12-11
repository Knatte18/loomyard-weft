# Keep strand identity records; refuse tents that reach tmux sockets

This change adds two things.
Reed now keeps a strand identity record outside every worktree, which places a strand by state no tented session can write.
The tenter check start now refuses a tent that could reach a tmux server's socket, or bind a socket in a directory lym guards.

## Strand identity records (`internal/reedengine`, `internal/lymdirs`)

Each strand reed adds gets a JSON record under the per-user lym state directory, in the new `lymdirs.ReedIdentityDirName` directory, filed as `<anchor hash>/<guid>` with its lock beside it.
The record holds the strand's GUID, full name, the anchor of the worktree whose engine added it, the starter (the `LYM_STRAND_NAME` of the adding process, empty outside a strand) and the path of reed's tmux server socket.
It also holds the strand's pane binding: the pane id and the pid of the pane's process.

- `addStrandLocked` writes the record before the launch; no resume, replay or relaunch creates one.
  A failed launch or a failed save of the add deletes it again.
- `launchStrandLocked` binds it to the new pane and the shell pid `capPaneMemoryLocked` now returns, so every add, resume, replay and relaunch binds it.
  No new bind site exists, so the pane-binary enforcement test's allowlist is unchanged.
- The binding is cleared where reconcile clears a gone pane, in `killStrandPanes`, at a hold (`EndStrandProcess`), and at a server rebirth.
  A rebirth clears every record in the anchor's directory, found by a directory listing rather than through `reed.json`.
- `clearConflictingPaneBindings` leaves the record alone, since `reed.json` is the tent's to write.
- The strand's removal, and the dead-name reclaim that goes through it, deletes the record only after the state save that persists the removal has succeeded.
  A record deleted earlier would leave a saved strand with no record, which nothing later recreates.
- `Down` and a pair's teardown delete the anchor's whole record directory, as they do its launch scripts.
- Reed binds, clears or deletes only a record whose worktree is its own anchor and whose socket is its own server.
  A GUID a tent writes into `reed.json` therefore reaches no other worktree's record.
- A record that cannot be written or rewritten is logged at Warn, and the reed operation goes on.
  The strand is then left without a record, the same as a strand added before this change.

`lymdirs.BrokerRunDirName` names the broker run directory, which this change only guards; nothing writes it yet.
`PATTERN-lym-files` lists both directories.
`reedengine.TmuxSocketDirs` and `reedengine.ServerSocketPath` export the socket resolution in `socketfile.go`.

## Tent reach check (`internal/shuttleengine`, `internal/tenting`, `internal/reedcli`)

`tentGuards` (new `tenterreach.go`) now owns the guarded-path list that `Runner.guardedPaths` built.
It adds the identity and broker run directories, both tmux socket directories (`tmux-<uid>` under `$TMUX_TMPDIR` and under `/tmp`), reed's socket directory, and creel's hub socket directory when the hub records a shortname.
`checkStart` is shared by the launch, revival and code-run paths, and now:

1. runs the existing write and read probe, and refuses a writable guarded path for all three starts, not only for a launch;
2. runs a second start that executes the hidden `lym reed tent-socket-probe` verb inside the tent.
   Before that start, `tenting.Confinement.CheckSockets` creates a listening canary socket in each tmux socket directory and in reed's socket directory, creating a missing one with mode 0700.
   It also lists the sockets present in those directories.
   Inside the tent, the verb connects to each canary, to each listed socket and to reed's server socket, and binds a socket in each guarded directory;
3. refuses a start that reaches any of them.
   The refusal names each path or socket, and as the way forward names narrowing the grant in the hub's `_tenter/grants.yaml` and approving again.
   A probe that itself fails inside the tent is a separate error whose way forward is to fix what tenter's output names, not to approve.

A revival and a code run now pass the guarded paths they compute, minus the engine's account files, which only a launch knows.
A revival or code run resolved inside a tent (`tenting.Inside`) makes neither check, since it reaches no more than the outer tent.
With `shuttle.tenting` off nothing here runs.
`RevivalWrap`'s signature is unchanged.

## Design decisions

- The identity records are filed one directory per anchor (`<anchor hash>/<guid>`), not per tmux socket key.
  `PATTERN-lym-files` keeps each directory of worktree state a confined session must not reach as one directory per anchor, so `Down` and a pair's teardown can delete it.
  A reader looking for a pane's record scans every anchor's directory for a record whose socket is its server.
- Because of that layout, the pair teardown in `internal/pairteardown` also deletes the anchor's record directory, beside its launch scripts.
- The starter comes from the adding process's own `LYM_STRAND_NAME`.
  Outside a tent that is the caller's own, trusted environment.
- The socket probe is a hidden verb, because a POSIX shell cannot open a unix socket.
  Its report is plain `connect <path>` / `bind <dir>` lines that `tenting` parses, not an envelope.
- Revivals resolved inside a tent skip the check, the same as code runs.
  Without the skip, a tent's own revival would have to create canaries in directories its tent may not reach.

## Bounds

- A strand started before this change has no identity record until it is added again.
- A tmux server under an arbitrary `-S` path, or under a `TMUX_TMPDIR` this process does not see, is not covered.
- A grant on a socket file that does not exist at the check grants nothing, so it is not caught and needs no catch.
- A session started before this lands keeps its tent's reach until it is launched or replayed again.

## To check by hand

- The socket check is tested against a real `lym` binary outside tenter.
  No run here put it through a real tenter on a machine with Landlock ABI 9, so the first launch under a policy that grants a tmux socket directory is worth watching for the refusal text.
- Check that the dead-name reclaim in `AddStrandUnless` (`internal/reedengine/strand.go`) deletes the reclaimed holders' records only after the add's own `SaveState` succeeds.
- No test covers `launchStrandLocked`'s call to the binder; check that call by reading it.

## Tests

- `TestTentReach` (shuttleengine) holds the check for a launch, a replayed line and a code run alike.
  A policy granting the test's `tmux-<uid>` is refused naming it, and the same starts without the grant go on.
  A grant on one socket file is refused naming it, as is a write grant over the identity or broker run directory.
  A code run inside a tent makes no socket check.
- `TestConfinement_CheckSockets` (tenting) runs the real probe verb through a built `lym` outside tenter.
  It checks that the canary, a listed socket and a told socket are reached, and that a writable directory is bound in while a closed, missing or plain-file entry is not.
  It also checks that no socket is left behind.
- `TestStrandIdentityRecords` (reedengine) covers the record's life: written at add, bound through the binder directly, cleared at a hold, deleted at removal, and kept when a removal is not saved.
  Another worktree's record under the same GUID is never touched.
- The existing launch test's expected guarded paths now include the new directories.
  The existing revival, code-run and credential tests run with a socket check that reaches nothing.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
