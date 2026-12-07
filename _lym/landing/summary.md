# Keep a stop the arbiter holds from reaching the orch

At `beam.autonomy: full`, a review escalation at a Code-Bouncer row reached the orch as a `[run watch]` line while the run's arbiter still held the stop.
The orch acted on it and `circling accept` and `continue` refused, since the arbiter holds the stop until its deadline.
The arbiter then settled the stop and the driver posted "Nothing to answer" to the orch as well.
A stop the arbiter settles now never reaches the orch.

## What changes

- **The run watch holds a stop the arbiter holds.**
  `dobbyengine.RunWatchDeps` gains an `ArbiterHolds` seam.
  When a new reading shows a halted child (any state but running or done) and the seam reads the stop as held, the watch keeps no reading and owes no line.
  The next tick reads the run again:
  once the arbiter resumes the run, the child is running and there is no stop to tell;
  once it hands on, or its deadline passes, the stop is told like any other.
  A hold that does not read holds nothing and is warned once per episode, so a failure never loses the stop.
- **One hold rule.**
  The run watch's seam, wired in the new `internal/beamcli/dobbyrunwatch.go`, judges the hold with the rule batten's state-changed notice already waits by.
  That rule is `battenshed.StopHold`, which this change exports.
  It reads the stop's arbiter facts through `arbiterstop.HoldReading`, takes the child status file's write time as the start of the stop and the driver's park marker as its end.
  No second copy of the rule exists.
- **The arbiter's settle is logged, not posted.**
  After a step consumes an arbiter resume at an awaiting stop, the Go driver logs the settle at Info and posts nothing to the run's parent.
- The autonomy module needs no change of its own: it mails the orch about a held stop only through the run watch's line, which no longer goes.

## Design decisions

- The hold is asked only when a line would otherwise be owed, so a run standing at a told stop costs no extra reads per tick.
- The run watch passes no "arbiter first seen off" time to `StopHold`, since it keeps no such memory: a stop whose arbiter is off is not held.
- The run watch's seams moved out of `internal/beamcli/dobbydeps.go` into `dobbyrunwatch.go`,
  so that file shrinks and its file-length ratchet entry drops from 1424 to 1410.

## Tests

- `TestRunWatch` gains rows for a held stop told only once the hold ends, a stop the arbiter settles never told, and a hold that does not read holding nothing.
- The Go driver's arbiter-resume row now expects no post to the parent; the rows that pinned the post's delivery paths (no orch recorded, a failed orch lookup, a failed send, a blocked stop) are gone with the post.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
