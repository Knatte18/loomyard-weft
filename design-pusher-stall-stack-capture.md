# Capture the goroutine stacks of a stalled pusher before the takeover ends it

`pusher-stall-stack-capture` · Note · bug, board, fabric

Depends on: [`pusher-hangs-after-wake`](design-pusher-hangs-after-wake.md)

## Seen

A pusher can keep its lock and stop attempting its push, so nothing reaches origin until the holder dies.
pusher-hangs-after-wake added a liveness takeover: a newcomer takes over a holder whose last attempt in the push ledger
is several intervals old.
The stall's cause is still unknown, and it does not need a suspend:
on 2026-12-09 in the loomyard hub, 16 board pushers found the lock held before that day's hibernate.
A silent holder writes no trace, so code reading cannot settle the cause.

## Aim

Before the takeover ends a stalled holder, capture the holder's goroutine stacks, for example by SIGQUIT with the holder's
stderr routed to a file kept under the hub's `.lym/`, and name that file in the takeover's log line.
The next stall then shows the wait the holder blocked in, and a follow-up fixes that cause.
