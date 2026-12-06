---
round: 1
focus:
  - "internal/slackengine/start.go `ensureThroughArea`: every starter that reaches it must have `startCreel` set. Does any `productionStarter` caller besides `EnsureRelay` and `EnsureRelayWhileAway` call `ensure` inside an area, so that a nil `startCreel` panics while some button is on?"
  - "internal/slackengine/start.go `ensureThroughArea`: the daemon start now runs before the supervisor status check and before the whileAway presence gate. Does a dobby tick that asks for no relay (presence not slack, or a live relay) still start the daemon on every tick, and does the entry's idea or the old `startCreelForAreaRelay` behaviour allow that?"
  - "The three callers in internal/orchcli/start.go, internal/fabriccli/anchordeps.go and internal/beamcli/dobbydeps.go: each passes a `startCreel` built from the right hub's location, and each fits the entry's 'when the process runs inside an area' condition. Does a caller pass a location that is not the relay's hub?"
  - "Scope against the entry's idea: it asks for a test that starts the relay through one of the three callers on a hub whose daemon is down. The diff's test sits in internal/slackengine/relay_test.go with a stubbed `startCreel`. Is the entry's test asked for, and does any test in the diff reach `creelcli.StartHubDaemon` through a caller?"
  - "Behaviour kept by the move out of internal/slackcli/wiring.go: `startCreelForAreaRelay` was skipped on a read error of the forwarding file and wrapped the daemon error. Does the new order, which reads forwarding first, keep the same error and no-button outcomes for `lym slack start` and `lym slack away`?"
  - "internal/slackcli/doc.go and internal/slackengine/doc.go: do the doc changes match the code, and do any docs or specs that describe where the daemon start happens still name the old place?"
  - "Test economy in internal/slackengine/relay_test.go `TestEnsureRelay`: the rewritten subtest folds three cases into one table. Is each case a distinct behaviour, and does the `EnsureRelayWhileAway` path have a test where the daemon start fires or does not?"
---

Seed focus for round 1 from the committed diff over the review base and the decision record's `## Goal`.
The record holds only the board entry, so the entry is the measuring stick.
