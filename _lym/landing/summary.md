# Batten notice holds for a starting arbiter; marker and start logged

The arbiter's in-flight marker is written before its agent starts, with its attempt and deadline,
and gets the agent's strand only once `Shuttle.Start` returns, which can be as late as the session's end.
The batten notice hold (`arbiterHolds` in `internal/battenshed/notice.go`) read the marker through `arbiterInFlightFrom`,
which set `Alive` only when a live reed row carried the marker's strand.
So for as long as the start blocked, the notice of a halted or awaiting child went out beside a running arbiter.

`arbiterInFlightFrom` now reads a marker with no strand as alive, with its deadline, without reading the reed directory.
The hold already bounds an alive arbiter by its deadline plus the report wait, so a strandless marker left behind by a failed stop still releases the notice.
A new row of `TestArbiterInFlightFrom` covers the strandless marker; it fails on the parent.

The marker's writes and removals left no trace, so nothing showed when the hold stood.
`internal/shedarbiter` now logs every marker write with its attempt, strand, deadline and why it was made
(before the start, once the start returned, a deadline extension),
and every removal with why (a failed start, a strand that could not be recorded, a settled stop).
`sheddriver.RunnerShuttle.Start` logs each return, with the started strand or the error.

## Design decisions

- The strandless rule lives in `arbiterInFlightFrom`, which the tackler hold shares.
  The tackler writes its marker only after its start returns, so a tackler marker always carries a strand and reads as before.
- The start-return log sits in `sheddriver.RunnerShuttle.Start`, the shuttle seam every shed-driven agent starts through,
  rather than in `shuttleengine.Runner.Start`, whose file may not grow under the line ratchet.
- `arbiterInFlightFrom` and `readTacklerAsArbiterMarker` move from `internal/battencli/wire.go` into `internal/battencli/inflight.go`,
  since `wire.go` sits at its line ratchet; its ratchet entry is lowered to the new count.
- The logs are for an operator reading the run's log, so no test pins them.

## Merge danger

**Door:** two-way
**Blast radius:** batten
