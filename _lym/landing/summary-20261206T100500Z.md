# Every relay start inside an area starts the hub's creel daemon first

Inside a closed area, the Slack relay runs outside the area under the area's supervisor.
No process outside the area may start an area hub's creel daemon, so the relay's first creel read waits until a process inside the area starts it.
`lym slack start`, `lym slack away` and switching a slack button on already started the daemon before asking for the relay.
Three other relay starts did not:
orch start's bring-up (`relayStarter` in `internal/orchcli/start.go`),
the anchor change (`StartRelay` in `internal/fabriccli/anchordeps.go`)
and the prime dobby's tick while the operator is away (`ensureSlackRelay` in `internal/beamcli/dobbydeps.go`).
Their relay retried its first read until some other in-area creel call happened to start the daemon.

## What changes

- `slackengine.EnsureRelay` and `EnsureRelayWhileAway` take a `startCreel func() error` argument.
  Every caller passes `creelcli.StartHubDaemon` for its hub, so no relay start can skip the daemon start:
  the compiler rejects a call without it.
- Inside an area, the starter's `ensureThroughArea` reads the forwarding file first.
  While some orch's button is on, it starts the daemon before anything else, whether or not the supervisor reports the relay live,
  and a daemon start that fails refuses the relay start without asking the supervisor.
  Outcomes are unchanged: `not-configured`, `terminal`, `live`, `forwarding-off` and `started` are answered in the same order as before.
- Outside an area `startCreel` is never called; the relay starts the daemon itself there, as before.
- `slackcli`'s own pre-start step, `startCreelForAreaRelay`, is removed, since the starter now does that work for every caller.

## Design decisions

- The daemon start is a required argument of the slackengine start rather than a step each caller adds.
  `slackengine` imports no `*cli` package and `creelcli` already imports `slackengine`, so the engine cannot call `creelcli` itself.
  A required argument makes a fifth caller pass the daemon start too.
- The test pins the behaviour at that shared starter, in `TestEnsureRelay`'s inside-an-area rows,
  not by driving one of the three callers on a hub whose daemon is down.
  The callers differ only in the closure they pass, and a real in-area daemon start cannot run from a test process outside an area.
  The rows cover a button on (daemon start, then the supervisor's start), no button on (neither) and a failed daemon start (no supervisor request).
- The daemon start keeps the semantics the slack verbs had: it runs while some button is on, even for a relay the supervisor reports live.
  A forwarding file that cannot be read is now reported before the supervisor's status is asked; both are errors, so only which one is reported can differ.

## Merge danger

**Door:** two-way
**Blast radius:** slack
