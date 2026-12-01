# The farm connection silence bound may drop a loaded farm and send calls local

`farm-silence-drops-loaded-farm` · Note · bug, gate

## Seen (2026-12-01)

`gatecli-tests-memory-farm` could not reproduce why a farm call fell back to this machine under load.
Its writer found no short dial or grant timeout on the route: the lease request has no timeout and the listener start bound is 30 s.
The one short bound left is the farm connection's 15 s silence in `farmwire.DefaultTiming`.
A stall under memory pressure can drop the farm, and a call in the redial gap reads "no farm is connected" and runs locally.

## Idea

Check whether the 15 s silence bound drops a live but loaded farm, and whether a call in the redial gap should wait for the redial rather than fall back.
