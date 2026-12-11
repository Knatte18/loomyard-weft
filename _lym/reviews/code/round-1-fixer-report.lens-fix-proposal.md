```yaml
lens: fix-proposal
outcome: reported
```

Task: as the fix-proposal lens, test each proposal the fixer applied as written (F1, F2, F4, F5, F6, F7) by trying to build a case where it is wrong.

**[LOW] F7: the web promote still keeps `depends_on` for a discussed note that lost its sketch label**
- **Changed text:** `internal/boardserve/write.go`, the `promote` handler. It passes `[]string{}` only when `boardengine.IsSketch(entry.Kind, entry.Types)` holds.
- **Summary:** The fix limits the `[]string{}` to entries carrying the sketch label. But some discussed notes without that label also become raddle tasks, so their promote from the web is still refused, and the refusal's way forward, `"depends_on":[]`, is still one the web request cannot send.
- **Evidence:**
  - `internal/boardengine/store.go:970-972` gives recipe raddle to any discussed note whose decision record is stored (`recordHeld`), with or without the sketch label.
  - `board.go`'s `PromoteTo` doc says the promote restores a sketch label that a note write dropped. So a discussed note with a stored record and no sketch label is a state real writes produce, and checking for the label misses it.
- **No easy substitute in the view:** `ViewEntry.DecisionFile` is set whenever the note is `Discussed` (`internal/boardengine/view.go:244-245`), whether or not the record file exists. Testing `DecisionFile != ""` would therefore also strip the waits of discussed notes that stay non-raddle.
- **Possible fix:** decide the raddle promotion where the record check lives, in the engine. For example, `PromoteTo` could take an option that drops `depends_on` when the promotion turns out to be raddle.

The other proposals held up. I found no case that breaks them:
- **F1:** `Rerender` callers `cli.go:440` and `configcli.go:849` already handle an error. The existing tests that call `Rerender` render successfully, and the gate passed.
- **F2:** B4 is a plain note handle, so the example's `depends_on` is accepted.
- **F4:** the change is wording only and matches the autonomy notice.
- **F5:** `"depends_on":[]` is a valid clear on the draft task and matches the Sketch alternative.
- **F6:** a raddle task only loses a wait, which `checkRaddleWaits` never refuses. Non-raddle dependents still move onto the sink parts, as the new test row shows.

I created no throwaway repository.

Tool calls:
1. Grepped `internal/boardengine/view.go` and `sketch.go` for `Discussed`, `Types` and `DecisionFile`, to see whether the view exposes the record-stored state. My context had only the `ViewEntry` struct, not how its fields are filled.
