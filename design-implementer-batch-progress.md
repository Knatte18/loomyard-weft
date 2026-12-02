# Overview shows the implementer row's batches: cards, done, time, left

`implementer-batch-progress` · Task · enhancement, webster, weaver, cli · draft

Depends on: [`implement-row-name`](design-implement-row-name.md)

## Seen (2026-12-02)

While Webster or Weaver implements, neither the overview nor the implementer pane shows how far the row has come.
Weaver runs one agent per batch, as it should, but gives no sign of which batch it is on or how many are left.
Webster shows the same gap.

## Idea

Under the implementer row in the overview, such as `Weave: Weaver` once `implement-row-name` lands, show per batch:

- the cards it holds;
- whether it has run, is running or waits;
- how long each finished batch took;
- how many batches are left.

Both implementers, Webster and Weaver, show it the same way.
