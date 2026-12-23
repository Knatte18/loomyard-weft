```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

**LOW: `internal/planparser/tablecells.go`, `tableCells` (`blankPrefix(line, blockMarkerRe)` on every line): in a pipeless table, a body row that opens with a `-`, `+` or `*` placeholder cell has its columns shifted by one.**
- Input: `Card | Tests` / `--- | ---` / `- | 5`.
- `blockMarkerRe` matches `- `, so the row becomes `  | 5`. `cellSpans` then takes the `|` as a leading pipe and puts `5` in column 0, `Card`.
- Removing card 3 therefore rewrites the Tests count 5 to 4. Before the fix, `5` sat under `Tests`, so it was reported as a lone number at most and never rewritten.
- GFM would read `- | 5` as a list item rather than a table row, but this code still treats it as a body row.
- Blanking the list marker only on the header line, or only when the next non-blank character is `|` on a header line, avoids the shift.

I found no other defect by tracing the code:
- **Callers:** all `renumberReferences` callers pass the new `reports` argument.
- **Index lines:** the inserted line is excluded by exact match, and card headings are never reported.
- **Tails and singular ranges:** `joinedEnd` and `singularWordRangeStart` behave on wrapped, cell and single-line references.
- **New tests:** the parent's red-check failure output shows each added row failing with its code broken. F6 (the narrower `cardColumnRe`) has no added test.

Outside my lens:
- The new sentence in `contracts/specs/loom-plan-spec.md` ("They also leave and report a reference in a Card Index line's intent, `to`, `through` or `thru` after the singular `card`, …") lists bare words as things that are reported, so it reads as garbled.
- The new `_lym/landing/summary.md` bullet says wrapped references behind a list marker are read, but only blockquote markers are blanked for wraps.

Tool calls: none.
