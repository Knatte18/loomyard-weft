# Halt counting closes its known gaps: refused attempts, unreadable facts and double-counted identities

`halt-count-known-gaps` · Task · bug, shed, loom

Depends on: [`driver-settles-stops`](design-driver-settles-stops.md)

## Seen

`stop-halt-count-task` (738b26127) lists three known gaps in its halt counting, which the driver's bound check reads:

1. A step that refuses the arbiter's attempt hands back with no facts recorded and no `settle:` line in its notice,
   and an escalation's `Awaiting` entry is not counted through its settle record.
2. A fresh awaiting stop whose facts cannot be read is handed back with no class and no stamp.
3. With an unreadable stop record, a resumed open attempt or a refused blocked start opens a new identity,
   so a halt with no history entry can count twice.

## Idea

1. Record the stop's facts and a `settle:` line on the refused-attempt hand-back, and count an `Awaiting` escalation through its settle record like every other halt.
2. Hand an unreadable-facts stop back with an explicit class and the usual stamp, and count it as a halt at its row.
3. When the stop record cannot be read, derive the identity from what the run state still holds, or refuse to open a new one and hand back naming the unreadable record.
