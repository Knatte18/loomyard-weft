# Batten notice holds for a starting arbiter, and arbiter marker writes and shuttle start returns are logged

`batten-notice-strandless-arbiter` · Task · bug, enhancement, batten, arbiter, shuttle

## Seen (2026-12-03)

`arbiter-verbs-refused-no-hold`'s Code-Review (finding F2) found that the batten notice hold, `arbiterHolds` in `internal/battenshed/notice.go`, still misses a running arbiter for as long as `Shuttle.Start` blocks.
`arbiterInFlightFrom` reads `Alive` only when a live reed row carries `marker.StrandGUID`, so a marker with no strand yet never holds the notice.
It is the same cause that task fixed for the circling verbs.

## Idea

`arbiterInFlightFrom` treats a strandless arbiter marker as alive until its deadline,
so the batten notice waits for an arbiter that is still starting, as the circling verbs now do.
