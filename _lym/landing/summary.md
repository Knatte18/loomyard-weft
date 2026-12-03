# The arbiter holds its stop from before its agent starts

At a Bouncer row, `lym loom circling accept` and `continue` admit the run's arbiter while its in-flight marker stands
before its deadline, and any other caller otherwise.
`internal/shedarbiter` wrote that marker only after the shuttle's `Start` returned,
and `Start` returns only once the session reads as started.
For the arbiter that read came at the session's end:
the driver logged no busy session state for any arbiter run, only idle-done just before the hand-back.
So while the arbiter judged, no verb saw the hold:
the arbiter's own `accept` or `continue` was refused with "no arbiter attempt holds the stop",
and another caller's was not refused on the arbiter's account.

The call now writes the marker, with the attempt number and deadline, before it starts the agent,
and adds the strand once `Start` returns.

## Design decisions

- A start that fails removes the marker, as does a failed record of the started strand when the arbiter is then stopped.
  If that stop fails, the marker stays until its deadline, since the arbiter may still be live.
- A marker write that fails before the start returns an error and starts no agent.
- When a later call settles the same stop, a marker with no strand counts as no marker for choosing the strand,
  the deadline and the cause of a hand-on; the attempt record decides those.
- A usage-limit extension still rewrites a strandless marker of the same attempt when the attempt record has a strand,
  so the verbs' hold does not end before the extended deadline.

## To check by hand

- The batten notice hold still misses a running arbiter for as long as `Shuttle.Start` blocks
  (`arbiterInFlightFrom` in `internal/battencli/wire.go`, read by `arbiterHolds` in `internal/battenshed/notice.go`).
  It reports the arbiter alive only when a live reed row carries the marker's strand,
  and the marker written before the start has none.
  This change does not fix that and does not make it worse: no marker existed in that window before.
- No live run with a real arbiter calling `lym loom circling accept` or `continue` was made.
  The tests use a fake shuttle.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter
