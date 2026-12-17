# A stuck tented writer or gate fixer is not recovered by a revive

`tented-stuck-writer-no-revive` · Task · bug · draft

Depends on: [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md)

## Seen

Found in docs/research/area-trial-sandboxes-round-3.md:
cs-quantity-iszero sat behind a blocked gate fixer for about 17 minutes of awake time,
and the sb-closed-reach writer waited on a question its orch never answered; revive refused or skipped both.
`lym tender revive` skips a pane holding a draft, and a session not stalled on an API error, by design.

## Idea

Keep revive's guard as it is, and make its skip visible:
when revive skips such a session, its output names why and the way out,
and it tells the run's parent through creel, so a stop no one can see does not stand.
Revive types nothing new into the pane.
