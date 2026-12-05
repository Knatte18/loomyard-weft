# Prove the closed area on a Landlock ABI 9 kernel

The closed area was built against Landlock ABI 9, but no machine had a kernel with it,
so the area's boot test `TestArea` and every other test that boots an area had always skipped.
Neve now runs 7.3.0-1007-oem, which answers Landlock ABI 11.
This change runs the proof there and fixes what it showed.

## What the runs showed

- **The resolve-unix probe passes.**
  `docs/research/platform/landlock-resolve-unix-probe/main.go` restricted one thread to its own test socket.
  That thread still reached the test socket, and a tmux socket, the session bus and the SSH agent each answered `EACCES`.
  ABI 9's `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` behaves as the area's design assumes, so the design stands unchanged.
  The study's preamble and index entry record the run.
- **`TestArea` ran in full for the first time.**
  Before this change, 11 of its 27 subtests failed, and the run took 258 s, most of it spent waiting on processes that never came.
  After it, all 27 pass in 24 s, none skipped.
- **`TestAreaEngineSessions` no longer skips for the kernel.**
  It now skips one check later, because `AREACLI_CLAUDE_CREDENTIALS` and the Codex login variable are unset.
  It needs the operator's login files to run, which this change does not provide.

## The product fault

An area's Slack relay runs outside the area as its supervisor's child,
and no process outside an area may start an area hub's creel daemon.
When the daemon was down, the relay's first creel read was refused on every retry,
and `lym slack away` in a pane failed once its wait ran out.
`TestArea/AwayFromAPaneSetsPresenceThroughTheSupervisor` failed on this before the fix.

Inside an area, `lym slack start` and `lym slack away` now start the hub's creel daemon
before they ask the supervisor for the relay.
The new `creelcli.StartHubDaemon` reaches a hub's daemon with no request and starts it when none answers,
through the new `creelengine.Client.Reach`.
Outside an area nothing changes, since the relay starts the daemon itself there.

## What the test assumed wrongly

The other failures were in the test, which had never run against the code it tests:

- `lym creel hubs` starts no daemon, so the flow now reaches each hub's daemon with `lym creel log`.
  This one fault caused most of the failures, which then cascaded: missing sockets, missing records, and 90 s waits on daemons.
- A bind on the existing supervisor socket answers `EADDRINUSE` before Landlock judges it.
  The refused bind is now one of a new socket beside it; the refused unlink still guards the socket itself.
- The hub's creel directory is granted a socket's creation and removal only, so that it holds the daemon's socket and nothing else.
  The test expected it to take a regular file.
  It now binds a socket there and expects a regular file to be refused.
- A pane's output holds the verb's log lines, so `lym reed add`'s answer is read from the last line.
- `lym config gate` over a running area's hub is refused from outside the area, so the flow writes the config from a pane.
- The area drops the test's own git configuration variable.
  The rig's user therefore gets a `~/.gitconfig` with an identity, as an operator's machine has,
  and the area file grants the hub's bare origins.
  Those lie outside the hub, where a real hub's origin is a network remote.
- The machine record lists an area hub's creel socket only while the area registry lists the hub,
  so the creel directory is read before `lym area stop`.

## Design decisions

- Where the test and the ruleset disagreed, the ruleset was kept and the test corrected.
  No grant was widened: the creel directory still refuses regular files, and the supervisor socket's directory still refuses binds.
- The daemon is started from the in-area verb, not from the relay, because the area's own rule forbids every process outside it from starting one.
  A daemon that dies while the relay runs is started again by the next creel call from inside the area.
- Every Landlock restriction in these runs was applied in a child process: the probe's own process and the areas the test booted over throwaway hubs.
  No process of a live hub restricted itself.
- The by-hand check, which boots an area on the live hub with `lym area start`, was not run.
  Booting a live hub's server inside an area while its sessions run on it puts that hub at risk, so the check is left to the operator.

## Merge danger

**Door:** two-way
**Blast radius:** slack
