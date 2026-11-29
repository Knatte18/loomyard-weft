# A fresh awaiting stop whose facts cannot be read hands back with no class and no stamp

`halt-unreadable-facts-unstamped` · Note · bug, shed, loom

Depends on: [`driver-settles-stops`](design-driver-settles-stops.md)

## Seen

`stop-halt-count-task` (738b26127) lists under "Known gaps":
a fresh awaiting stop whose facts cannot be read is handed back with no class and no stamp,
so the parent cannot tell what kind of stop it is or whether it was counted.

## Idea

Hand such a stop back with an explicit unreadable-facts class and the usual stamp, and count it as a halt at its row.
