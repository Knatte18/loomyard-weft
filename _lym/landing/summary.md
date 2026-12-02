# Gate run record lists the memory guard's kills

A gate tier run's JSON record now says whether the memory guard killed part of the run, and which test binary it killed.
Until now a kill showed only as a `memory guard killed` log line.
The guard's own tests write that same line, so counting lines never told whether a real run had been killed.

## What changes

- `gateslot.RunRecord` gains `guard_kills`, a list with one `gateslot.GuardKill` per test binary the guard killed in the run, in kill order.
  Each entry names the binary's file name, its pid, its package directory, its `-test.run` filter, the resident memory its tree held when killed (`held_mb`), and `slice_pressure` when other load drove the kill.
  A run with no kill omits the key.
- `gaterun.GuardKill` keeps the printed `Line` and holds the recorded kill as `Killed`, which the guard fills from the facts it already logged.
  `Stops.SlicePressureOnly` reads the slice-pressure flag from there.
- `finishTierRun` in `gatecli` copies each kill of the run's stops into the record.
  It does this for local runs, farm runs and reruns alike.
- `farmwire.GuardKill` gains `binary`, `pid`, `dir`, `filter` and `held_mb`.
  `farmserve` sends them and the farm attempt in `gatecli` reads them back, so a kill on the farm lands in the caller's record too.
- The `gatecli` package doc describes the new field.

## Design decisions

- The fields added to `farmwire.GuardKill` leave `ProtocolVersion` as it is, the same way the farm's `Hello` gained `threads` without a bump.
  A farm server of an older build sends a kill without the new fields.
  Its record entry then holds only `slice_pressure`, and the `gateslot.GuardKill` doc says so.
- The record keeps the binary's file name rather than its full path.
  `go test` builds that path in a temporary directory, so the package directory is the useful locator and the file name is enough to name the binary.

## Tests

- `TestMemoryGuard` checks the recorded kill of every row that kills, including slice-pressure kills and a binary that cannot be described.
- `TestRunTierMemoryGuard` checks that a tier run's record lists the guard's kill and lists none when the guard is off.
- `TestDecodePairing` pins the new JSON field names of `farmwire.GuardKill`.
- The farm runner's Linux memory-guard case checks that the wire result names the killed binary.

## Merge danger

**Door:** two-way
**Blast radius:** gate
