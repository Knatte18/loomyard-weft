```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked every claim the fix added or rewrote against the code at HEAD.

**LOW.** D5's changed text says an escalation the arbiter does not admit is one "which the drive relays with its parent notice and hands back". That holds only when the escalation's parent-notice stencil rendered.
- At `internal/shedadapters/bouncer.go:1707-1714`, a failed `renderEscalation` leaves `notice` empty but still returns Awaiting.
- `internal/sheddriver/driverules.go:299-302` then takes the plain-hand-back rule ("an awaiting stop: planned hand-back") rather than the relay rule.

The halt is still unstamped, so it is still D5's and nothing is chased wrongly. The wording should cover both cases, for example "which the drive hands back, relaying its parent notice when it has one". The D9 line "for an escalation the drive relayed" has the same gap, since a hand-back with no notice has no relay notice to rule on.

These claims hold:
- The non-admitted path: `EscalationPending` is the recipe's `escalationEligible` reading, which is `arbiterstop.EscalationEligible` (`internal/shedarbiter/seam.go:16-20`, `internal/loomcli/drivewiring.go:152`). A refused escalation therefore reads false and never reaches the arbiter rule.
- `handOver`'s fallbacks retrack the stop with `classOf(stop, driveDecision{}, driveFacts{})` (`internal/sheddriver/drive.go:540`, `:548`).
- A halt at Beam-Await is an error stop (`internal/beamcli/land.go:408-409`).
- A parked row yields and leaves the run as it was (`internal/loomshed/dependencyawait.go:154`, `internal/shedengine/run.go:513`).
- The stall chase runs before the gate-hold notice (`internal/dobbyengine/loop.go:766`, `:770`).
- A level that reads off drops the run's severe memory (`internal/dobbyengine/severe.go:193-194`).
- A pause keeps the run's stalls (`severe.go:280-297`).
- Batten never respawns a halted child (`internal/battenshed/innerrun.go`, doc comment).
- The support log's line that the Bouncer is the only producer returning Awaiting matches the only `return shedengine.Awaiting` in production code.

One claim is not verified: that the raddle split approval waits with the run in the running state. The approve verb's text (`internal/loomcli/raddleverbs.go:165-200`) suggests an interactive session waiting on the operator, but I found no producer outcome that pins it.

Further calls:
- grep for `EscalationPending` assignments and arbiter refusal routing in `sheddriver`. My context did not show how a refused escalation is routed.
- read `drive.go` `facts`, `shedarbiter/seam.go` `Seam` and the `EscalationEligible` callers. My context lacked the source of `EscalationPending`.
