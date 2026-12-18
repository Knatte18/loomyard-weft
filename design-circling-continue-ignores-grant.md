# circling continue refuses at the hard cap although an extra-round grant is on record

`circling-continue-ignores-grant` · Task · bug, loom, burler · draft

Depends on: [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md), [`planparser-exten-followup-8869ec`](design-planparser-exten-followup-8869ec.md)

## Seen

Run peer-service-pairing, 2026-12-18, Plan-Bouncer round 4 at hard cap 4 (cause budget).
The run held an extra-round grant at `_lym/reviews/plan/hard-cap-grant.yaml` (round 4, with the escalation's hash),
yet `lym loom circling continue peer-service-pairing` refused at the hard cap and named raising `plan.hard_max_bounces` instead.
The orch had to accept the round unconverged.

## Idea

`circling continue` honours a grant recorded for the escalated round and runs the one extra round it grants,
or the verb that writes the grant is removed, so no run is told an extra round exists when none can run.
