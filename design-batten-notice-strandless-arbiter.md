# Batten notice holds for a starting arbiter, and arbiter marker writes and shuttle start returns are logged

`batten-notice-strandless-arbiter` · Task · bug, enhancement, batten, arbiter, shuttle · running · Code-Burler-Review

## Seen (2026-12-03)

`arbiter-verbs-refused-no-hold`'s Code-Review (finding F2) found that the batten notice hold, `arbiterHolds` in `internal/battenshed/notice.go`, still misses a running arbiter for as long as `Shuttle.Start` blocks.
`arbiterInFlightFrom` reads `Alive` only when a live reed row carries `marker.StrandGUID`, so a marker with no strand yet never holds the notice.
It is the same cause that task fixed for the circling verbs.

## Idea

`arbiterInFlightFrom` treats a strandless arbiter marker as alive until its deadline,
so the batten notice waits for an arbiter that is still starting, as the circling verbs now do.


## From issue #377

Imported from [issue #377](https://github.com/Knatte18/loomyard/issues/377).

The arbiter's in-flight marker is ephemeral and its writes are not logged, and the shuttle logs nothing when `Start` returns.
Tracing why the arbiter's circling verbs found no hold therefore had no record to read.
The only hint was that the driver trace for the arbiter has no `busy` session state, while every other role's trace has one.
Before noticing that, the investigating agent spent many reads ruling out path mismatches and marker removals.

This is abnormal because the marker decides whether the arbiter's verbs find a hold, yet no log, trace or run record shows when it was written or whether it ever was.

Suggested fix: log a line when the arbiter's marker is written, removed or rewritten, and a line when a shuttle start returns.
Either line would have shown the cause at once.

Provenance: task `arbiter-verbs-refused-no-hold`, note `Darn-Write.md`.
