## Goal

```markdown
## Seen (area-abi9-proof review, 2026-12-05)

Inside an area, `lym slack start` and `lym slack away` now start the hub's creel daemon before they ask the supervisor for the relay (`startCreelForAreaRelay` in `internal/slackcli/wiring.go`).
Three other relay starts skip that step:
orch start's `relayStarter` (`internal/orchcli/start.go`), the anchor change's `StartRelay` (`internal/fabriccli/anchordeps.go`) and the dobby tick's `EnsureRelayWhileAway` (`internal/beamcli/dobbydeps.go`).
Their relay's first read waits until some other in-area creel call starts the daemon; `firstRead` in `internal/slackengine/relay.go` retries meanwhile.
No run has shown a fault on these paths.

## Idea

Give the three callers the same daemon start, `creelcli.StartHubDaemon` when the process runs inside an area, with a test that starts the relay through one of them on a hub whose daemon is down.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - relay-caller-level-test-missing (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
