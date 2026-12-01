# Report a kept landed pair as kept and back off its teardown

The dobby's leftover teardown leaves a landed run's pair standing while origin lacks one of its tips or a landing the pair carries is still owed.
It answered that keep with no error, which the dobby reads as a removal.
So the dobby logged `teardown <slug>: pair removed` for a pair still on disk, retried it after one probe interval with no backoff, and regenerated the hub workspace file on every attempt.
`docs/research/hub-services-cpu-profile.md` records 333 such lines in under eight hours for one pair.

## What changes

- `dobbyengine` gains `PairKeptError`, the teardown result of a pair left standing on purpose, carrying the reason it stays.
- `tearDownLeftover` in `internal/beamcli/dobbydeps.go` returns a `PairKeptError` for a kept landed pair.
  `landedPairStays` now returns the reason, one for a tip origin lacks and one for a landing still owed, instead of a bool.
- The dobby logs `teardown <slug> kept: <reason>` at the first keep of an episode.
  It waits on the pair as on a failed teardown: one probe interval, then twice the last wait up to an hour.
  A change from kept to failing, or back, logs the new outcome once.

## Design decisions

- The kept result travels in the existing `map[string]error` channel as a typed error, so the teardown seam's signature stays as it is and the dobby tells a keep from a failure with `errors.As`.
- The hub workspace file is still regenerated after each teardown call.
  The backoff makes those calls rare for a pair that keeps staying.

## Tests

- `TestTearDownLeftovers_RemovesALandedAndACancelledPairAndTheirWorkspaceFolders` now expects a `PairKeptError` with the exact reason for a pair whose tip origin lacks and for one whose landing is owed, where it expected nil.
- A new `TestTearDownLeftovers` subtest pins the kept log line, the backoff schedule, and the lines logged when the outcome turns to failing and then to removed.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
