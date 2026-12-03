## Fixed

`TestCall_VerdictOutcomes/a_marker_that_cannot_be_written_stops_the_started_arbiter_and_refuses` (`run stops = 0; want 1`), in commit `716db71e3`.

Cause: `160b9f6e0` moved the first in-flight marker write ahead of the agent's start.
The row blocked the marker path before the call began, so the call refused at that first write and started no arbiter.

Fix, in `internal/shedarbiter/call_test.go` only: the row now makes the marker unwritable during the start, so the write recording the started strand fails.
Its assertions (an error and one run stop) are unchanged, and no product code changed.

A marker write that fails before the start (refuse, spawn nothing) now has no row of its own.
I added none, as no failure asked for it.

## Left

None.

`lym gate test ./internal/shedarbiter` and `lym gate test --gate darn-write` both pass.
