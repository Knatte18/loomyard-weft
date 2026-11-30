```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix (all Settings-table and hub-cap sites).

Unchecked findings: none. F1 is the only finding the fixer changed. F2 is `decision`-class and left to the parent.

I reran F1's search. The sites F1 named (header, rows, `hubSettingsLine` and its doc, the `boardengine/doc.go` Settings paragraph, `docs/overview.md`, the summary's README bullet and design decision) are all covered. I found no test that asserts the old hub line or table shape. Two sentences about the table's cells were not updated:

1. **LOW**: the `unreadBeamText` comment in `internal/boardengine/beammodes.go`, which the fix made stale.
   - It reads "unreadBeamText stands in each Settings cell of an open beam whose settings were not read."
   - That is now false for the new `Hub max runs` cell. `settingsSection` appends the hub value to every row, including an unread beam's, and its new doc says "a beam not read on this machine included".
   - It needs to say each of the beam's own setting cells.

2. **LOW**: the `internal/boardengine/doc.go` Settings paragraph, around the changed lines 159-160.
   - Line 159 now lists "the hub's max runs" among what a row shows.
   - Line 162 still says a left-out beam "reads as not read on this machine", without saying its hub cell still shows the hub value.
   - Lines 167-168 say "A setting is bold when the project sets it itself. Otherwise it is italic with the place it inherits from". The new cell is a plain code span (`hubMaxRuns = codeSpan(...)`), neither bold nor italic.

Tool calls:
- `git grep` with an `:!_lym/...` exclusion: failed on pathspec syntax. The search was F1's set of sites, which my context did not hold in full.
- `git grep` without the exclusion, plus a grep of `_lym/landing/summary.md`: every site naming the Settings table, hub line or hub max runs. My context had only a narrower search, taken before the fix.
