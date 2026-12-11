# Drop a review escalation forward whose round is settled before the orch acts

`escalation-forward-settled` · Note · enhancement, loom, dobby

## Seen

Three times on 2026-12-11 a review escalation forwarded to the orch had already been accepted by the time the orch ran `lym loom circling accept`, which refused with "not awaiting".
The forward asked the orch to settle a round that something else settled first.

## Idea

Read the run state again before the forward goes, and drop a forward whose round is no longer awaiting;
or have `circling accept` on a round already accepted answer that it is settled and needs nothing, in place of the not-awaiting refusal.