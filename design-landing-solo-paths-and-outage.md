# Batch the landings that still land alone, and hold the landing lock through a farm outage

`landing-solo-paths-and-outage` · Task · enhancement, bug, landing, gate, loom · draft

Depends on: [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md), [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md)

Two gaps left by landing-batch-keeps-place make a waiting run merge the moved parent and run its landing gate again.

## 1. Paths that still land alone

A landing that takes or drops a pull request, and a run whose fixer change its pre-verify did not judge at the task head,
still land alone while other live runs wait in the landing queue.
The arbiter of landing-batch-keeps-place ruled F5 of round 1 at Code-Bouncer: accept as exceptions the three paths that land alone:
a landing that takes or drops a pull request (`mayLead`, `landsAtOnce` and `dropsBeamRecord` in `internal/landingshed/finalize_batch.go`),
a run whose fixer change pre-verify did not judge at the task head (`decideLead`),
and a failed landing-queue read in `othersQueued` (`internal/landingshed/finalize_queue.go`).
The fixer listed them under 'Remaining solo landings' in `_lym/landing/summary.md`.

Take such landings into a batch, or have them wait behind the queued runs; the plan picks which, per path.

## 2. Hold the lock through a farm outage

landing-batch-keeps-place bounds its reruns of a batch gate that fails with no failed run (`chainGateReruns`).
After the bound the leader halts, its loop ends, and the next lock holder's `takeBatch` skips the held entry because its owner is not live.
That holder gates a new chain without the halted run and lands ahead of it, so the halted run must merge and gate again.
Code-Bouncer round 2 finding F13 was ruled option (a), but the round passed at its hard cap without building it.

- In the batch rerun loop, drop the `chainGateReruns` cap for a gate that fails with no failed run:
  keep gating the same chain under the batch's gate mark, with a backed-off wait before each call, until a call judges code or the context ends.
- Do the same for a lone gate under the lock in `gateStop`.
- Hold the parent lock through a farm outage, so no queued run rebases or gates again (operator: hold the lock so the gate need not run again).
- Reword the place claims in `internal/landingshed/doc.go`, `internal/landingqueue/doc.go` and the batch gate header to match.
