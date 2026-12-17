# A stuck tented writer or gate fixer is not recovered by a revive

`tented-stuck-writer-no-revive` · Task · bug

Depends on: [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md)

## Seen

Found in docs/research/area-trial-sandboxes-round-3.md:
cs-quantity-iszero's gate fixer, opened at 20:30:59, was blocked by the orch's account and its session shows an expired login;
it accounts for about 5 minutes of awake time, not the 17 the run stood after its commit,
10 of which were the gate's own failing build.
The sb-closed-reach writer waited on a question its orch held back for the operator's choice on the test tier.
By the orch's account revive refused the first and skipped the second.
`lym tender revive` skips a pane holding a draft, and a session not stalled on an API error, by design.

## Idea

Keep revive's guard as it is, and make its skip visible:
when revive skips such a session, its output names why and the way out,
and it tells the run's parent through creel, so a stop no one can see does not stand.
Revive types nothing new into the pane.
