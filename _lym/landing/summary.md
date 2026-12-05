# Prove the closed area on Landlock ABI 9 and fix the faults it showed

The closed area had never run: every kernel the rig met answered below Landlock ABI 9, so `TestArea` and each other test that boots an area skipped.
Neve now runs 7.3.0-1007-oem, which answers ABI 11, and the area's boot test ran there in full for the first time.
This change records that result, corrects the test where it assumed wrongly, and fixes the one product fault the run showed.

## What changes

- The `landlock-resolve-unix-probe` passed on 7.3.0-1007-oem, which answers Landlock ABI 11, on 2026-12-05.
  The research note and `docs/research/README.md` record the result; the design is unchanged.
- `TestArea` in `internal/areacli` is corrected where its subtests failed on assumptions the code does not hold:
  - `lym creel hubs` starts no daemon, so the flow reaches each daemon with `lym creel log`.
  - A bind on the supervisor's existing socket answers `EADDRINUSE` before Landlock judges it,
    so the refused bind is one of a new socket beside it.
  - The hub's creel directory takes the daemon's socket and no other file; the flow binds a socket there and is refused a regular file.
  - A pane's output holds the verb's log lines, so `strandName` reads the answer of `lym reed add` from the last line.
  - `lym config gate` over a running area's hub is refused from outside it, so the flow runs it from a pane.
  - The area drops the test's git configuration variable, so the rig user gets a `~/.gitconfig` with an identity,
    and the area file grants the hub's bare origins, which lie outside the hub.
  - The machine record lists an area hub's creel socket only while the area registry does,
    so the flow reads the creel directory before `lym area stop`.
- Product fault: inside an area, `lym slack start` and `lym slack away` asked the supervisor for the relay without starting the hub's creel daemon.
  No process outside the area, the relay included, may start that daemon,
  so with the daemon down the relay's first creel read has no daemon to reach.
  `startCreelForAreaRelay` in `internal/slackcli/wiring.go` now starts the daemon first, through the new `creelcli.StartHubDaemon`,
  which calls the new `creelengine.Client.Reach`.
  `Reach` returns once the socket accepts a connection, sends no request and reads no response.
  No test was added for `startCreelForAreaRelay`, `StartHubDaemon` or `Reach`, so none failed before the fix;
  `TestArea` exercises the in-area slack verbs.

## Design decisions

- The daemon start acts only inside a closed area and only while some orch's slack button is on in the forwarding file.
  With no button on, no relay is asked for, so `lym slack away` sets the presence without needing a daemon.
- The fix lives in `internal/slackcli`, `internal/creelcli` and `internal/creelengine`.
  The fault is in the in-area slack verbs, and the supervisor's own spawn is refused outside the area by `hubgeom.RefuseSpawnOutsideArea`,
  so the daemon must be started from the verb's side, inside the area.
- Landlock is applied only in child processes the tests start; nothing in this change makes `lym` or the test process restrict itself.

## To check by hand

- `lym area start` was not run on the live hub, since booting the hub's server inside an area while its sessions run risks the hub.
  Boot an area there and check that its connect barrier and socket grants hold.
- The in-area relay starts that bypass `slackcli`'s `ensure` still ask the supervisor for a relay with the daemon possibly down:
  `relayStarter` in `internal/orchcli/start.go`, `StartRelay` in `internal/fabriccli/anchordeps.go`
  and `EnsureRelayWhileAway` in `internal/beamcli/dobbydeps.go`.
  Their relay's first read waits until some other in-area creel call starts the daemon; `firstRead` in `internal/slackengine/relay.go`
  retries every refusal but a strand-pane one.
  Check that this recovery is enough, or give these callers the same daemon start.
- Run `TestArea` in `internal/areacli` on a Landlock ABI 9 kernel; the research note records that it ran in full on Neve's 7.3 kernel.

## Merge danger

**Door:** two-way
**Blast radius:** creel
