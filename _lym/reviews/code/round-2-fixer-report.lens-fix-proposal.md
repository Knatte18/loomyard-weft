```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the F1 change (the `Hub max runs` column the reviewer proposed).

The proposal holds in code: `header` and each `row` are fresh slices with matching cell counts, `settingLabels` is not mutated, and mode lines still range over `mode.settings()` only. Putting the hub value in every row does leave two neighbouring statements wrong.

1. **LOW**: the comment on `unreadBeamText` (`internal/boardengine/beammodes.go`, the unread-texts const block), which the fix did not update.
   - Summary: it is now false for the new column.
   - Evidence: the comment says "unreadBeamText stands in each Settings cell of an open beam whose settings were not read." `settingsSection` now appends `hubMaxRuns` after `b.settingCells(project)`, so an unread beam's row ends in a cell holding the hub value (or "not read"), not `unreadBeamText`.
   - `internal/boardengine/doc.go` has the same gap: "An open beam the reader leaves out reads as not read on this machine", although its row now carries a hub value.

2. **LOW**: the Settings paragraph of `internal/boardengine/doc.go`, around the rewritten "A row shows ..., max runs and the hub's max runs."
   - Summary: later sentences of the same paragraph do not hold for the new cell.
   - Evidence: "A setting is bold when the project sets it itself. Otherwise it is italic with the place it inherits from". The new cell is a plain code span (or `unreadText`), neither bold nor italic, for every row, the root's included.
   - "A value that did not read costs its own cell": an unread hub cap now fills a cell in every row.

Tool calls: none.
