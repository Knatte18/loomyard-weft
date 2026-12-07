```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set.

1. **LOW**: `_lym/landing/summary.md`, `## Tests` section.
   The fix added a "Rename matching" bullet and the decorator wording under `## What changes`, but the test list was not updated.
   It still says only "a method rename" for `TestGlyphChain_TypeScript`, which now also renames a `$`-suffixed method and a decorated method.
   It also omits the new `TestTypeScriptDecoratorsEnd` and the `$` rows in `TestRenameSignature`, though the latter pin behaviour that changes for every alphabet.

2. **LOW**: `internal/planglyph/handle_test.go`, the doc comment of `TestRenameSignature`.
   It still says the test "covers the receiver-clause hazard", but the two added rows cover `$` as part of an identifier, which involves no receiver.

Nothing else disagrees:
- No reference to `identifierMatcher` or `identifierPattern` remains.
- The status allowlist key follows the move to `renameHeadFrom`.
- The reworded `planparser/doc.go` agrees with the `seedByPath` doc.
- No other `src/shop/#` or `src/lib/#` spelling is left outside the run records.

Tool calls:
- One grep over the repository for removed symbols, old spellings and twin wording on none-kind seeding and rename docs, because my context showed only a search of `internal` made before the edits.
