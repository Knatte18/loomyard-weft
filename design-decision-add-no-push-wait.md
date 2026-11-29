# lym loom decision add returns before any push

`decision-add-no-push-wait` · Note · bug, loom, board, fabric

## Seen

On 2026-11-29 one `lym loom decision add` of a single entry took 43 to 44 s from the orch on Neve, at load 16 to 25 on 12 cores.
The verb takes the run's decision lock, commits the record, copies it onto the board entry and notifies the run's live agents;
it returns only after all of that.
Which step takes the time is unmeasured.

## Idea (operator, 2026-11-29)

Pushing happens asynchronously in the background: no verb waits on a push.
`decision add` returns once the record is committed locally and the live agents are told, in about a second.
The board copy and every push of the records or Bolt side go to a background sync that retries on its own.
First measure each step of the verb, and fix whatever else takes more than a fraction of a second.
