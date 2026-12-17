# A stuck tented writer or gate fixer is not recovered by a revive

`tented-stuck-writer-no-revive` · Task · bug

Depends on: [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md)

## Seen

Found in docs/research/area-trial-sandboxes-round-3.md:
cs-quantity-iszero stood for about 17 minutes of awake time after its commit, 10 of them in the gate's own failing build.
Its gate fixer, opened at 20:30:59, ran its own gate call until the hibernation at 20:34:20
and stopped on an expired login 2 minutes after the wake.
That a draft in its input box had a revive refused is the orch's account; the session does not show it.
The sb-closed-reach writer waited on a question its orch held back for the operator's choice on the test tier,
and by the orch's account a revive skipped it.
`lym tender revive` skips a pane holding a draft, and a session not stalled on an API error, by design.

## Idea

Keep revive's guard as it is, and make its skip visible:
when revive skips such a session, its output names why and the way out,
and it tells the run's parent through creel, so a stop no one can see does not stand.
Revive types nothing new into the pane.
