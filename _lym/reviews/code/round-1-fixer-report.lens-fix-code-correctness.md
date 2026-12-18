```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix set (F1, F3, F4, F5, F7, F8, F9) for correctness. I made no tool calls and found no wrong results, broken callers or passing-with-defect tests.

**LOW — `internal/dobbyengine/autonomyfold.go`, `stricterVerdict` doc comment.** The comment says "A verdict the ranking lacks counts as the strictest, so the fold never widens a step it cannot read." The new F5 guard in `planCellFold` drops every folded-row value outside `verdictStrictness` before `stricterVerdict` sees it. The `rank` returning -1 branch is now unreachable from the fold, so the comment describes behaviour that no longer happens. The `result[]` merge only ever sees ranked values. Evidence: the added `if !slices.Contains(verdictStrictness, ...) { ...; continue }` runs before `result[target] = stricterVerdict(result[target], value)`. This is cosmetic and breaks nothing. Trimming the comment and the `-1` branch would be the cleanup.

Checked and correct:
- **F1:**
  - Input: `account_letters: 5`, so `accountLettersForRename` errors. With one carry, `letters` is nil and `holdNumbers` is true. `RenameEntryAccount` still renames `default` to `auto` and holds legacy numbers.
  - `RewriteEntrySettings` runs the carries, and `lettersUnread` makes both return paths report skipped. With no carries it returns early as before.
  - The new test fails with the early return forced (the red-check showed `run_settings` kept `drift`). That also shows the test really hits the unreadable-list path.
- **F3:**
  - Input: `RootCells` with `Read` true and an `intake@full` operator override. `Decide` returns operator, so the manual text shows.
  - With `RootCells` zero (the old rows), execution falls through to the old level-based case, so those rows are unchanged.
  - `Root.Autonomy.Unread` is still checked first.
  - The test reader now always sets `RootCells`. The `DidNotRead` row passes a zero value, so it behaves as before. The red-check failed on the new row.
- **F4:**
  - Input: `Read` false. The reader returns one `UnreadPlace`, so `Decide` answers the narrowest verdict for `intake@full` and `tidy-remove-note@full`.
  - The `autonomySubject` extraction keeps `autonomyReader`'s message unchanged, and the `stopclass` import is used.
  - A refusal also gives `Read` false, but the level reader errors in that case and the intake step doesn't run.
  - No test was added. That is acceptable under the test-economy rule.
- **F5:**
  - Input: `darn-from-triage@full: lym` beside `task-from-note@full: operator`. The first goes with its "since its row is gone" line, and the second folds to `note-to-task@full: operator`.
  - Both source entries are unset, and no `lym` value reaches `set`.
  - The red-check failed on the new row.
- **F7, F8, F9:** text and rename only. Nothing else in the visible code references the old test name.

Throwaway repositories created: none.

Further tool calls: none, because my context already held every changed file and the red-check output.
