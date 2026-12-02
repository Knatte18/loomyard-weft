# Record each memory guard kill in the tier run record

A tier run record now lists the test binaries the memory guard killed in that run, under `guard_kills`.
Until now a kill showed only as a `memory guard killed` line in a log.
The guard's own tests print the same line, so a count of log lines could not tell a real kill from a test of the guard:
the Finalize time study counted 102 such lines, all from those tests.
A study or report can now read real kills from the records.

Each entry holds the killed binary's file name, its pid, its working directory, its `-test.run` filter,
the memory in MB the binary and the processes it started held together, and `slice_pressure`.
`slice_pressure` is set when other load filled the memory limit, so the kill judged no code.
The list is in kill order, covers every cause of a kill, and is absent from a run with none.
A record written before this change lacks the field whatever the guard did.

## Design

- `gaterun.GuardKill` keeps the printed `Line` and carries the kill as `gateslot.GuardKill` in `Killed`.
  The guard builds the record entry where it kills, so a local run and a farm run record the same facts.
- `farmwire.GuardKill` gains the same fields, and `ProtocolVersion` goes from 4 to 5 because the message shape changed.
  A listener and a farm of different protocols refuse each other's lease, as for any earlier bump.
  The listener tests that pin the protocol number follow.
- A farm run with no verdict still records the kills of a run that finished, since the guard did kill those binaries.
- Merged copies of one tier run list every copy's kills, copy by copy.

## To check

- No farm was paired with a build of the new protocol in this change; the farm path is covered by the runner integration test only.

## Merge danger

**Door:** one-way
**Blast radius:** farm
