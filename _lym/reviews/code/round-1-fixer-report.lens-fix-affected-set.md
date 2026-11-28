```yaml
lens: fix-affected-set
outcome: reported
```

Checked the fix-affected-set lens: whether the fixes cover every member of each set-shaped finding.

**Unchecked findings:** F2, F3, F5, F7, F10, F11. Their premises are single sites or behaviours rather than sets, or are `decision`-class (F5). F6 and F8 (coverage sets) I judged from context without a search.

**Searched, fully covered:**
- **F1:** the only non-test `"retile"` literal left is the constant's definition.
- **F12:** `docs/overview.md:349` is the only overview site.
- **F13:** no substring assert is left in `retile_test.go`.

**Findings:**

1. **LOW:** `internal/reedcli/doc.go`, the retile paragraph (F9's set; the fix changed only `internal/kwinplace/doc.go`).
   - It still reads "leaves a window whose mode is off where it is". It omits a mode that cannot be read, which `Retile`'s doc, the kwinplace package doc and the summary now all state.
   - Evidence: `internal/reedcli/doc.go`: "It reads each window's placement mode as `place-window` does, and leaves a window whose mode is off where it is."

2. **LOW:** `internal/kwinplace/retile.go`, the reason block comment and the `UnplacedWindow` / `NotPlaced` docs (the set of texts describing unplaced windows, touched by F4 and F3).
   - They still say "Why a retile leaves an open window where it is", "a retile left where it is" and "NotPlaced holds the windows left where they are".
   - The new `reasonNotLanded` and the failed-apply entries cover windows that the apply script was told to move, and may have moved. The put-back apply can also re-tile them.
   - Evidence: `apply.js` sets `w.desktops = [target]` and calls `sendClientToScreen` before reporting. `reasonNotLanded` sits under that block comment.

3. **LOW:** `internal/kwinplace/retile.go`, the put-back loop (F4's set, "every apply whose report is read").
   - The first apply now reads its `ApplyReport`, but the second one discards it: `if _, err := f.Apply(ctx, gridOrder(...))`.
   - So a window that the rebuild did not tile, or a member it moved off the desktop, goes unreported. The members stay under `Retiled` and are recorded from the first apply's report.
   - This only matters if KWin behaves differently on the second apply of the same desktop. A rebuild that runs and leaves the stranded window without a zone (the capped case) adds nothing to its `NotPlaced` reason either.

**Tool calls (4 of 6):**
- grep for `"retile"` and `retile:` literals in Go files: my context did not show a repository-wide search for F1.
- grep for `retil` across `.md`, `.go` and `.yaml`: my context lacked the other places that describe the retile.
- grep for substring asserts and apply-report stubs in the kwinplace tests: this confirms F13 and F4 coverage in the edited test files.
- `internal/reedcli/doc.go` lines 22–40: the paragraph's full text was not in my context.
