# The board README shows a queue number only on a task that can start

`readme-queue-number-ready-only` · Note · enhancement, board

## Seen (operator, 2026-11-29)

The board README showed `q1` on `keep-landed-run-records`, a task in layer D that waits on three unlanded dependencies.
Its place is right: a released task keeps its release order while it waits, and starts ahead of later releases once nothing holds it.
But a front number on a task that cannot start reads as if it starts next.

## Idea

Show the queue number only on a task nothing holds, and number those in start order;
mark a waiting task with what holds it, such as `after <slug>`, and keep its release place out of sight.
