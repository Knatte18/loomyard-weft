# Show repeat count and last time on folded halt note history rows

A halt note written for a repeated halt now shows that the halt is a repeat and when the newest one happened.

The status history folds a repeated budget-exempt Stuck into its last entry, counting it in `Repeats` and `LastAt`.
The halt note dropped both, so each later note ended on the first halt's time and read as stale.
A folded row now renders like this, with `routed to <producer>` still last when the row has a route:

```
- <producer> / stuck / <first time> / repeats <N>, last at <time>
```

Closes #434

## Design notes

- Rows that fold nothing render as before.
- `haltnote.Parse` now recognizes the fields after the time by their prefix instead of by position,
  and reads the new field into `Row.Repeats` and `Row.LastAt`.
- `history_entries:` is unchanged, so it can stay the same from one repeat halt to the next.
- A binary without this change reads the new field of a folded row as part of `Row.RoutedTo`.
  The halt note reader in `internal/reportengine` does not use history rows, so its stop report is unaffected.

## Merge danger

**Door:** one-way
**Blast radius:** haltnote

A revert does not rewrite halt notes already written with the new field.
