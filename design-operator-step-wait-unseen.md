# A run waiting on a step only the operator can take shows nowhere the operator looks

`operator-step-wait-unseen` · Task · bug, dobby, orch · draft

Depends on: [`autonomy-full-module`](design-autonomy-full-module.md), [`stall-watch-fixes`](design-stall-watch-fixes.md)

## Seen

On 2026-12-16, area-trial-sandboxes-round-3 waited over two hours at Darn-Write for two `lym tenter approve` runs only the operator can make.
The wait reached the operator only as a line in the orch chat. No board entry, status bar sign or Slack knock-off showed it.
The stall watch read it as an overrun, and the piecer and chase handed it back to the orch, which only repeated it in chat.

## Idea

When a run, a piecer or the orch finds that a run waits on an operator-only step, lym files a `user` note for that step itself, with the exact commands, and names it on the status of the run as the reason it waits.
The stall watch then reads such a run as waiting on the operator, not as overrun, and the knock-off on Slack names the note.