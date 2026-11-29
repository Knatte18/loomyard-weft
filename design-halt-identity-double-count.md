# An unreadable stop record opens a new stop identity on resume, so one halt can count twice

`halt-identity-double-count` · Note · bug, shed, loom

Depends on: [`driver-settles-stops`](design-driver-settles-stops.md)

## Seen

`stop-halt-count-task` (738b26127) lists under "Known gaps":
with an unreadable stop record, a resumed open attempt or a refused blocked start opens a new identity,
so a halt with no history entry can count twice against the row's bound.

## Idea

Derive the identity from what the run state still holds when the stop record cannot be read, or refuse to open a new one and hand back naming the unreadable record.
