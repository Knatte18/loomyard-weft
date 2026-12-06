# End a tackler's strand once its verdict is read

A tackler's strand used to stay open and idle after the tackler wrote its verdict and ended its turn.
`concludeWait` in `internal/sheddriver/tackler.go` stopped the strand only on the failure paths (died, timeout, API error, no verdict).
On a finished run with a verdict nothing ended it, so the pane stood until removed by hand,
and a message to it woke it for a turn that only restated the verdict.

Every path that reads a verdict file now stops the strand first, through the new `stopAndConclude`, and then concludes the verdict.
The paths are the wait in `concludeWait`, the re-attach after a timeout extension, `attachAndConclude`, and the rerun branch of `settleExisting` that finds a verdict already on disk.

## Design decisions

- A stop that fails is logged and the verdict stands.
  The strand then stays as it did before this change, and failing the call would discard a verdict the tackler already wrote.
- In `settleExisting`, a marker the call owns (same attempt number, non-empty strand) names the strand to stop.
  It outranks the attempt record's strand, which a driver that died right after the start may hold empty.
- `attachAndConclude` and the re-attach in `concludeWait` now resolve the strand guid before the not-found branch,
  so a run found already finished stops the right strand.
- `doc.go` records that the call ends the strand once it reads a verdict, and that a failed stop is logged.

## Tests

`agentFake` in `tackler_test.go` tracks live strands: a start opens one, and either stop path closes it.
`TestTacklerCall_SpawnPath` now asserts that no strand is live after any call that returns an envelope,
and that stops equal started strands, which replaces the per-row stop counts.
`TestTacklerCall_Rerun` gains a row for a verdict on disk with an owned marker, and expects the stopped strand in the rows that conclude a verdict.

Nothing was left unrun by hand.

## Merge danger

**Door:** two-way
**Blast radius:** sheddriver
