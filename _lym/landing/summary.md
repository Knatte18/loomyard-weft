# Hold the batten notice for a starting arbiter, and log its marker

The batten notice for a halted or awaiting child now waits for an arbiter that is still starting.
The arbiter's in-flight marker carries no strand guid until `Shuttle.Start` returns, which can be as late as the session's end.
`arbiterInFlightFrom` matched that empty guid against the pair's live reed rows, so the marker held nothing during that time.

Arbiter marker writes and removals, and the return of a shed agent's start, are also logged.
Before, the `loom: arbiter spawn` line was the only trace of the first write, and it did not name the marker.
The rewrite after the start returned, the deadline-extension rewrite, the removals and the start's return left no log line of their own.

Closes #377

## Design decisions

- A marker with no strand guid reads as alive without reading the reed directory.
  The hold stays bounded by the marker's deadline plus `noticeReportWait`.
  A strandless marker left behind by an arbiter that is gone therefore holds the notice until that bound passes.
- `internal/shedarbiter` logs each marker write with the run, attempt, strand, deadline and reason,
  and each removal with the run and reason.
- The start-return line is in `sheddriver.RunnerShuttle.Start`: Info with the role and strand, or Warn with the role and error.
  Callers of `StartGated` that do not go through `RunnerShuttle` get no such line.
- `arbiterInFlightFrom` and `readTacklerAsArbiterMarker` move from `internal/battencli/wire.go`
  to the new `internal/battencli/inflight.go`, and the file-length ratchet for `wire.go` is lowered to match.
  The tackler hold reads through the same function.
  A strandless tackler marker therefore reads as alive too.
  The tackler's first marker write follows a start that returned a strand,
  but `TacklerCall.extendDeadline` writes whatever guid it is handed, which may be empty.
  This change adds no marker logging for the tackler.

## Merge danger

**Door:** two-way
**Blast radius:** batten
