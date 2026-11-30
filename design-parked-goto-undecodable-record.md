# Parked goto with an undecodable plan-ahead record names a way forward that fails

`parked-goto-undecodable-record` · Note · bug, loom

## Seen

`parked-run-state` (`1aa403c9f`) left its Code-Review finding F8 open: when the working plan-ahead record does not decode, every goto fails after its move with the way forward "run the same goto again".
That goto fails the same way until the record is repaired, and `TestParkedGoto_OverRealHub` asserts that text for exactly this case.

## Idea

Give the decode failure its own way forward that names the record's path and how to repair it (or remove it so Ahead-Check takes it again), and change the corrupt-record row of `TestParkedGoto_OverRealHub` to assert it.
