# Show the repeat count and last time on a folded halt note history row

The status history folds a repeated identical step, such as a budget-exempt Stuck, into its last entry, counting it in `Repeats` and `LastAt`.
The halt note's history rows carried only producer, outcome, first time and route.
A note written at a second or third halt of the same step therefore ended on the first halt's row and time, and read as a stale copy of the first note.

## What changes

- `haltnote.Row` gains `Repeats` and `LastAt`.
  `Render` writes a folded row as `- <producer> / <outcome> / <at> / repeats <N>, last at <time>`,
  with the `routed to <producer>` field after it when the row has one.
  An unfolded row renders as before.
- `Parse` reads each field after the third by its prefix, so it reads the route and the fold in either order and skips a field it does not know.
- `writeHaltNote` in `internal/loomcli/halt.go` copies `Repeats` and `LastAt` from each status history entry into its row.

## Design decisions

- The fold field sits before the route so a row reads in time order: when the step ran, how often it repeated, then where the run went.
- The friction note `internal/loomcli/entryobservation.go` writes through `writeHistoryRows` is left as it is; the requirement covers the halt note only.

## Tests

- `TestWriteHaltNote_NamesAnomalyProducerReasonAndHistory` gains a row whose history holds a Stuck folded twice; it fails on the base, whose note lacks the fold field.
- `TestRenderParse` gains a folded, routed row that renders with both fields and parses back to the same `Note`.

## Merge danger

**Door:** one-way
**Blast radius:** friction

A halt note written by this build and read by an older binary's `Parse` puts the fold field into `RoutedTo` for a folded row, since the old parser takes the fourth field as the route.
Reverting the change does not rewrite notes already on disk.
