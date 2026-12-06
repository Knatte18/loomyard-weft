# End a tackler's strand once its verdict is read

The shed driver's tackler call stopped the tackler's strand only when the tackler failed:
it died, timed out, ended on an API error or left no verdict.
A tackler that wrote its verdict and ended its turn kept its pane open and idle after the run had moved on,
until someone removed it by hand.

## What changes

`TacklerCall` in `internal/sheddriver/tackler.go` now ends the strand before it concludes a verdict file, through a new `stopAndConclude`:

- after a wait on the tackler, in `concludeWait`, through the same stop the failure branches already use:
  the started run's own `Stop`, or `StopStrand` for a strand the call attached to;
- when a re-run finds the attempt's verdict already on disk, in `settleExisting`, through `StopStrand` on the attempt's recorded strand.

Shuttle's stop of a run that already ended as done leaves its record as it is and removes only the strand,
so the run's recorded outcome does not change.

## Design decisions

- A stop that fails after a verdict is logged as a warning, and the verdict still stands.
  The failure paths return an error on a failed stop, since the tackler may still be at work there.
  A tackler that wrote its verdict has finished, so the worst case of a failed stop is the idle pane this change removes,
  and throwing away a valid verdict over it would cost more.
- The re-run path stops the strand too, so a verdict read after the driver restarted also leaves no strand behind.

## Tests

`internal/sheddriver/tackler_test.go`'s fake shuttle now tracks which started strands are still live.
`TestTacklerCall_SpawnPath` checks that every call returning an envelope leaves no live strand,
whether the tackler wrote its verdict or failed; this replaces the count of run stops.
`TestTacklerCall_Rerun` now expects the attempt's strand to be stopped on each row where a verdict is read.
Both fail without the fix.

## Merge danger

**Door:** two-way
**Blast radius:** shed
