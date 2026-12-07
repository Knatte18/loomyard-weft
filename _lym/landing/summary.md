# Keep a stop the arbiter holds from reaching the orch

At `beam.autonomy: full`, a review escalation at a Code-Bouncer row reached the orch as a `[run watch]` line while the run's arbiter still held the stop.
The orch acted on it, and `circling accept` and `continue` refused, since the arbiter holds the stop until its deadline.
The arbiter then settled the stop, and the driver posted "Nothing to answer" to the orch as well.
Now the run watch holds its line while the arbiter holds the stop, and a settle by the arbiter is only logged.

## What changes

- **The run watch holds a stop the arbiter holds.**
  `dobbyengine.RunWatchDeps` gains an `ArbiterHolds` seam.
  While it reads a halted child's stop as held, the watch keeps no reading and owes no line.
  Only a stop the child's halt alone makes is asked about:
  batten still runs, the run is neither paused, cancelling nor cancelled, and no waiting driver died.
  If the arbiter resumes the run, there is no stop to tell.
  If it hands on, or its deadline passes, the stop is told like any other.
  A hold that does not read holds nothing and is warned once per episode, so a read failure does not lose the stop.
- **The hold rule is batten's.**
  The seam, wired in the new `internal/beamcli/dobbyrunwatch.go`, judges the hold with `battenshed.StopHold`, which this change exports.
  Batten's state-changed notice already waits by that rule.
  The driver's park marker ends the hold.
  The start of the stop, and when the arbiter was first seen off, come from the episode batten recorded, read through the new `battenshed.StopEpisode`.
  With no episode of the child's state recorded, the stop starts at the child status file's write time.
- **The arbiter's settle is logged, not posted.**
  After a step consumes an arbiter resume at an awaiting stop, the Go driver logs the settle at Info and posts nothing to the run's parent.
- The autonomy module is unchanged: holding the run watch's line keeps it from forwarding one.

## Design decisions

- The hold is asked only when a line would otherwise be owed, so a run standing at a told stop costs no extra reads per tick.
- The run watch times a stop slightly differently from batten's notice.
  A verdict the child recorded after batten's episode began starts the stop anew for the run watch, since the child halted again before batten saw it run.
  Batten's own notice still times such a stop from the earlier episode.
- The run watch's seams moved from `internal/beamcli/dobbydeps.go` to `dobbyrunwatch.go`, and the old file's length ratchet drops with it.

## Tests

- `TestRunWatch` covers a held stop told once the hold ends, a settled stop never told, an unreadable hold, and a held child stop of a paused run or a stopped batten.
- `TestArbiterHoldsChildStop` pins the hub reader of the hold over a task pair: the park marker, the recorded episode, a later verdict and the child's state.
- The Go driver's arbiter-resume row now expects no post to the parent, and the rows for the post's delivery paths are removed.

## To check by hand

- `TestArbiterHoldsChildStop` drives `arbiterHoldsChildStop` over blocked and running children only.
  No test runs that reader over an awaiting escalation, the stop seen in the failure above.
- `arbiterHoldsStop` in `internal/dobbyengine/runwatch.go` may not withhold a stop the arbiter does not settle.
  Confirm that its exclusions are enough: a stopped batten, a died wait, and a paused, cancelling or cancelled run.
- `arbiterHoldsChildStop` takes the stop's start from batten's recorded episode, or from a later verdict.
  With no episode of the child's state recorded, it falls back to the status file's write time,
  which a rewrite of the file during the stop moves.
  Confirm that the fallback is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** orch
