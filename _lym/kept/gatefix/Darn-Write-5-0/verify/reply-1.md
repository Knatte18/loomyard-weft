# Gate fix reply

## Fixed

All three cases of `TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds`
(`ALiveGateProcess`, `AnAgentMidTurn`, `AnUnreadableAgentRead`).

The fault was in the test's setup, not in the product code.
The harness child has a zero status write time, so the row is first seen at the first probe tick.
These cases did not probe until two hours into the work, so the row stood about 71 minutes at the end,
under its 90-minute bound.
Each case now probes once before the work starts, so the work holds the stall off past the bound.
No assertion changed.

`lym gate test ./internal/dobbyengine` and `lym gate test --gate darn-write` both pass.

## Left

Nothing.
