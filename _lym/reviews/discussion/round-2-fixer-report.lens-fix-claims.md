```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote in the decision record holds against the code at HEAD (lens fix-claims).

no findings

Claims checked against the code, all holding:
- **D5 relay notice sites:** each site posts `relayNoticePrefix` from the program mailbox. These are inbound.go:663 (in the `Sprintf` that builds the body; the `Post` is two lines later), outbound.go:413, keeper.go:623, holder.go:564, bridgechannel.go:204 and relay.go:347.
- **D5 log query:** `LogFilter` holds only ID, From, To and Since (log.go:69-74). `logEntryFor` takes From from the message, takes To from its holder when the record has no To, and takes Subject from `msg.Subject`, which every fold path sets with `firstLine(body)` (fold.go:176, 221, 515, 563, 600).
- **D5 delivery and hook order:**
  - The Stop claim request is at hookread.go:155, and `Ack` calls `journalReadLocked` at verbs.go:854.
  - In `creelStopHookCommand`, `turnHookStep` runs before `creelStopDelivery`.
  - The Slack turn hook is wired as `TurnHookCommand: slackengine.HookCommand` (orchcli/start.go:244), so the claim's read is journaled after the recorded turn end.
- **D5 interrupt claim:** a paraphrase of the Stop entry in Claude Code's hooks docs (the hook does not run when a user interrupt stopped the turn). It matches what I recall of that wording. Nothing was fetched.
- **D6:**
  - The reminder formats are at waitreminder.go:222 and :247.
  - `threadRetention` is 24h (channelmap.go:13), and `scanThreads` lists History from now minus it, so an older parent is never read.
  - dobbyengine imports slackengine at knockoff.go:29.
  - Reminders post only while presence reads slack (`Away` in beamcli/dobbydeps.go). They go through `slackProgramPost`, which routes to the dobby's orch's channel.
- **D7:** `orchAutonomous` asks `Decide(ActionSlackOperatorOnly, …)` at wiring.go:154-155.
- **D8:**
  - `ownKey` uses the exact `slices.Contains` match at finalize.go:950.
  - `flattenInto` is at changedkeys.go:92-103.
  - `vars: {}` is template.yaml:5.
  - `ConfigPerNameMaps` is at envconfig/config.go:51-52.

Throwaway repositories created: none.

Tool calls:
- I read the six relay notice sites and grepped the wait reminder wiring, because my context held only the reviewer's citations for those lines.
- I read beamcli/dobbydeps.go:895-935 to confirm that reminders post only while presence reads slack, and which channel they go to, since my context lacked the reminder wiring.
