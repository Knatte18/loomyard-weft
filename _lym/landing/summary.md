# Start the creel daemon on every in-area relay start

Inside a closed area, the relay runs outside the area, where no process may start the hub's creel daemon.
Its first creel read therefore waits on a daemon that some process inside the area started.
Only `lym slack start` and `lym slack away` started that daemon first.
Orch start, the anchor change and the prime dobby's tick asked for the relay without it,
so their relay's `firstRead` kept retrying until some other in-area creel call brought the daemon up.
No run showed a fault on these paths.

## What changes

The daemon start moves from `internal/slackcli` into `internal/slackengine`, so no caller can skip it.

- `EnsureRelay` and `EnsureRelayWhileAway` take a `startCreel func() error` argument.
  `ensureThroughArea` calls it after the supervisor's status check and before the relay request, only while an orch's button is on.
- The four callers each pass `creelcli.StartHubDaemon` bound to their location:
  `wireProduction` in `internal/slackcli/wiring.go`, `relayStarter` in `internal/orchcli/start.go`,
  `hubAnchorDeps` in `internal/fabriccli/anchordeps.go` and `ensureSlackRelay` in `internal/beamcli/dobbydeps.go`.
- `startCreelForAreaRelay` is removed.
  The package docs of `slackcli` and `slackengine` state the rule.

## Design decisions

- The daemon starts only while some orch's slack button is on, as before.
- It does not start for a hub that is not configured, nor for a dobby tick under a presence other than slack.
  Those starts ask for no relay.
- A live relay still gets its daemon start: `ensureThroughArea` starts the daemon before it returns on a live status.
- A failed daemon start returns an error and asks for no relay.
- Outside an area `startCreel` is never called: the relay starts the daemon itself.
- `ensureThroughArea` now reads the forwarding file before it asks the supervisor for its status.
  A read error there surfaces before a status error.

## To check by hand

- `internal/slackengine/relay_test.go:1236`: no test runs `relayStarter`, `StartRelay` or `ensureSlackRelay` as inside an area
  on a hub whose creel daemon is down.
  `TestEnsureRelay` covers the starter with a stubbed `startCreel`,
  so a caller that passes a nil or wrong daemon start goes uncaught.
  The callers reach the in-area branch only through the production starter,
  whose inside-area answer comes from the real host check, with no seam a caller's test can set.
- `internal/slackengine/start.go`, `ensureThroughArea`: on the prime dobby's tick inside an area with a button on and a slack presence,
  the daemon start runs on every tick, including ticks that find the relay live.
  A failing daemon start turns each such tick into a tick error that the old path did not raise.

## Merge danger

**Door:** two-way
**Blast radius:** slack
