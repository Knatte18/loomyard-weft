# Gate fix reply

Both failures are fixed in the decision record, and `lym loom validate-discussion` now reports ok.
None are left.

- `citation-path-missing`, line 99 (`internal/pythonimpact`): the task creates the package, so I added ` (new)` after the backtick.
- `citation-path-missing`, line 184 (`docs/glyph.md`): the file belongs to the quarry repository, so neither ` (new)` nor ` (removed)` applies.
  I reworded the sentence to name it as quarry's glyph document, with the path no longer in a code span.
  The decision is unchanged.
