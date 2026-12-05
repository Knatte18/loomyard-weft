# Prime's dobby trims the Go build cache by itself

The Go build cache on a busy machine had grown to 306 GB, 27 GB of it used in the last day.
`buildcache.Trim` already removes entries no build used for a day, but only `lym cleanup --apply` ran it, and nothing started that on its own.
Now the prime's dobby runs the same trim by itself.

## What changes

- `internal/dobbyengine/cachetrim.go` adds the trim step.
  It is due when no trim has started yet, a day after the last one started,
  or six hours after it once the landing count has counted a landing since.
  The step runs on every tick, whatever else holds the scheduling, since it touches no run or hub record.
- The trim runs on its own goroutine, one at a time, so a walk of a large cache never holds a tick.
  Its outcome is one dobby log line at a later tick: the entries and MB removed and the cache directory, why it read no cache, or the error.
- `State.CacheTrim` keeps the last start and a landing mark.
  The start is recorded before the trim runs, so a restarted dobby, or a trim that failed, waits for the next due time instead of retrying every tick.
  `countLandings` sets the landing mark when it counts a fresh landing.
- `Deps.TrimBuildCache` is the seam.
  `internal/beamcli/dobbyprime.go` wires it on the prime's dobby alone, over `buildcache.Trim` with the scoper the hub's gate config names.
  The upkeep gate call, the prime's other seam that reads the gate config, moves into the same file,
  so `dobbydeps.go` shrinks by nine lines and its file-length ratchet entry drops to 1587.
- `stepFailed` now logs any dobby step, the trim step's read and write errors among them, not only intake and triage.

## Design decisions

- The trim stays a seam returning one line, so `dobbyengine` imports neither `buildcache` nor `gateslot`, keeping its import allowlist.
- Only the prime's dobby trims: the cache is machine-wide, and the prime's dobby runs on the hub's owner machine.
- The farm needs no new trim.
  A farm's Go build cache lives in its RAM root, where every language's caches share one bound,
  and a grant over that bound already trims the least recently used items.
- The two intervals are constants, not config keys, since nothing yet asks to tune them.

## Tests

`TestTrimBuildCache` in `internal/dobbyengine/cachetrim_test.go` drives the landing count and the trim step over a fake trim and a temp state record:
a table of due and recent trims, with and without a landing since, plus one trim at a time, the outcome's log line, and a failed trim that waits for its due time.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
