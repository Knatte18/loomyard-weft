```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix change set against its siblings, docs and the sets the findings name (fix-code-consistency).

**Findings whose set I left unchecked:** none. I re-ran the search for each finding's set: F2 (cleanup segment docs and help), F5 (statements of the store removal rule), F1 (raddle report docs, the `RaddleRow` field docs and test helpers) and F3 (the `Prune` doc and the consumers of `PruneResult.RaddleStores`).

**[LOW] `internal/cleanupcli/cli.go:22`: the verb's `Short` line still lists only "done board entries"**
- **Changed text:** F2 changed the segment help line at `internal/cleanupcli/cli.go:40` to "done board entries and the raddle stores they leave unused (lym board prune)".
- **What was left:** the same command's `Short` text at line 22 was not updated. It reads "remove the hub prime's routine leftovers: finished batten runs, done board entries, old handoffs, scratch, logs and temp". So the one-line summary still leaves out the raddle stores the board segment now deletes.
- **Evidence:** `internal/cleanupcli/cli.go:22`, as shown by the grep for "done board entries".

**Siblings checked that agree with the change:**
- **F5:** these all state the same removal rule as the new `internal/boardcli/doc.go:84` line:
  - `internal/boardcli/cli.go:366-367` and `:422`
  - `internal/boardengine/board.go:672`
  - `internal/cleanupcli/cli.go:40`
- **F3:** the prune help at `internal/boardcli/cli.go:366-367` says prune prints the stores it removes. A store it fails to remove is now logged and left out of `raddle_stores`, so the help still holds.
- **F3:** the consumers `internal/battencli/land.go:178` and `internal/boardcli/cli.go:382` only log or print `RaddleStores`, so neither depends on the old error.
- **F2:** `internal/cleanupcli/doc.go:47` defers to `lym board prune`'s behaviour. No cleanupcli test asserts the exact keys of the board segment's map.
- **F1:** `internal/reportcli/raddle.go:23-28` and `docs/overview.md:984` say "the summed session cost of its filed parts' runs". The new `ComputeRaddle` doc narrows "runs" to those committed while the store was live, which does not contradict them.
- **F1:** no other test calls `landedPart` or `storeSketch`, so the new sha format and the `storeSketchCreated` split reach nothing else.

No throwaway repositories created.

Tool calls:
1. Grepped for "done board entries" and "board prune" across `internal` and `docs`, because my context lacked the docs that list the cleanup segment outside `internal/cleanupcli/cli.go`.
2. Grepped the docs that state the raddle store removal rule, because the F5 set reaches files my context had not read.
3. Grepped the report docs and the consumers of `RaddleStores` and `RemoveAll`, because the F1 and F3 sets reach callers and help text my context lacked.
4. Read `internal/reportcli/raddle.go:18-40`, `internal/boardcli/cli.go:362-372` and the raddle lines of `internal/boardengine/doc.go`, because my context lacked the text of the sibling help.
