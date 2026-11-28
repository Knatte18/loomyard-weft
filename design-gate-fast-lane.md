# A task the operator marks fast lane ranks first in the gate slot queue

`gate-fast-lane` · Note · feature, gate

## Seen

On 2026-11-28 the landing queue task waited behind many other runs for one of two gate slots, while it is the task that would shorten every later landing.
Gate slots rank only by `gateslot.SlotPriority`: the parent lock's holder, then implementers, then the rest.
No task can be put first, so the orch had to pause five unrelated runs by hand to free slots for it.

## Idea

The operator marks one or more tasks fast lane on their board entries (operator, 2026-11-28: several tasks can have priority, not only one).
Every gate call of a marked task's run waits at a rank above `PriorityImplementer`, below `PriorityLockHolder`, so marked runs take the next free slots before unmarked runs' calls; among marked runs the usual rank and arrival order hold.
The mark is shown on the board and in `lym gate status`, and the operator clears it as easily as setting it.
