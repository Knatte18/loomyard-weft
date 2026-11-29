# A step that refuses the arbiter attempt records no stop facts, and an escalation Awaiting entry goes uncounted

`halt-count-refused-attempt` · Note · bug, shed, loom

Depends on: [`driver-settles-stops`](design-driver-settles-stops.md)

## Seen

`stop-halt-count-task` (738b26127) lists under "Known gaps":
a step that refuses the arbiter's attempt hands back with no facts recorded and no `settle:` line in its notice,
and an escalation's `Awaiting` entry is not counted through its settle record.
So the halt count the driver's bound check reads can miss these halts.

## Idea

Record the stop's facts and a `settle:` line on the refused-attempt hand-back, and count an `Awaiting` escalation through its settle record like every other halt.
