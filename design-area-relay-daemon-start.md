# Inside an area, three relay starts skip the creel daemon start

`area-relay-daemon-start` · Task · enhancement, slack, creel, orch, dobby · starting · Worktree-Create

Depends on: [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md)

## Seen (area-abi9-proof review, 2026-12-05)

Inside an area, `lym slack start` and `lym slack away` now start the hub's creel daemon before they ask the supervisor for the relay (`startCreelForAreaRelay` in `internal/slackcli/wiring.go`).
Three other relay starts skip that step:
orch start's `relayStarter` (`internal/orchcli/start.go`), the anchor change's `StartRelay` (`internal/fabriccli/anchordeps.go`) and the dobby tick's `EnsureRelayWhileAway` (`internal/beamcli/dobbydeps.go`).
Their relay's first read waits until some other in-area creel call starts the daemon; `firstRead` in `internal/slackengine/relay.go` retries meanwhile.
No run has shown a fault on these paths.

## Idea

Give the three callers the same daemon start, `creelcli.StartHubDaemon` when the process runs inside an area, with a test that starts the relay through one of them on a hub whose daemon is down.
