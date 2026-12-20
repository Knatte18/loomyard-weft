# Hold the landing lock through a farm outage instead of halting the batch leader

`landing-lock-held-through-outage` · Task · bug, landing, gate

Depends on: [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`landing-batch-ke-followup-377eee`](design-landing-batch-ke-followup-377eee.md)

## Seen

landing-batch-keeps-place bounds its reruns of a batch gate that fails with no failed run (`chainGateReruns`).
After the bound the leader halts, its loop process ends, and the next lock holder's `takeBatch` skips the held entry because its owner is not live.
That holder gates a new chain without the halted run and lands ahead of it, so the halted run must merge and gate again.
Its Code-Bouncer round 2 finding F13 was ruled option (a), but the round passed at its hard cap without building it.

## Wanted

- In the batch rerun loop, drop the `chainGateReruns` cap for a gate that fails with no failed run: keep gating the same chain under the batch's gate mark, with a backed-off wait before each call, until a call judges code or the context ends.
- Do the same for a lone gate under the lock in `gateStop`.
- The parent lock is held through a farm outage, so no queued run rebases or gates again (operator: hold the lock so the gate need not run again).
- Reword the place claims in `internal/landingshed/doc.go`, `internal/landingqueue/doc.go` and the batch gate header to match.
