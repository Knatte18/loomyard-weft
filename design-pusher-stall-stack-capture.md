# Capture the goroutine stacks of a stalled pusher before the takeover ends it

`pusher-stall-stack-capture` · Task · bug, board, fabric · running · Code-Burler-Review

## Seen

A pusher can keep its lock and stop attempting its push, so nothing reaches origin until the holder dies.
pusher-hangs-after-wake (91921b365) added a liveness takeover: a new pusher takes over a holder that took the lock over an hour ago
and whose owed attempt has been due for over an hour.
The stall's cause is still unknown, and it does not need a suspend:
on 2026-12-09 in the loomyard hub, 16 board pushers found the lock held before that day's hibernate.
A silent holder writes no trace of where it blocks, so code reading cannot settle the cause.

## Aim

Before the takeover ends a stalled holder, capture the holder's goroutine stacks, for example by SIGQUIT with the holder's
stderr routed to a file kept under the hub's `.lym/`, and name that file in the takeover's log line.
The next stall then shows the wait the holder blocked in, and a follow-up fixes that cause.
