```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals the fixer carried out.

1. **MEDIUM. `_lym/plan/15-planparser-findings-table.md`, the new silent-row sentence: "such as the silent rename shapes of `TestValidate_RenamePairShape`: the file self-glyph pair and the pair under `language: none`".**
   - The sentence gives the file self-glyph pair as an accepted input the golden plan does not hold, but the golden plan holds one.
   - `internal/planparser/testdata/goodplan/05-rowmapper-rename.md` has ``- `//internal/boardengine/rows.go` -> `//internal/boardengine/rowsjson.go` `` beside a glyph-to-handle symbol rename.
   - `checkRenamePairShape` exempts that pair through `isFileRenamePair` (both sides are self glyphs), so `TestValidate_GoldenFixture_ZeroFindings` already asserts the silent side.
   - A coder following the card gets a contradiction, a redundant row under its own rule.
   - The `language: none` pair is a valid example. Dropping the file-pair example fixes it.

2. **MEDIUM. `_lym/plan/31-burlerengine-records-table.md`, the new marker sentence: "those rows derive the copy's path from `ParentCopyPath`, as the settle test does".**
   - The same card says each row "asserts the records it leaves and its refusal, from literals". A settle row that derives the copy's path from the function under test breaks that.
   - A coder who follows the literals rule writes `round-1-review.parent.yaml` in the row. The `TestParentCopyPath` keep reason ("which the ... settle rows derive from the function under test") is then false, and the test is redundant with the row.
   - The card needs to state the derivation as an exception to the literals rule, or let the settle rows take the literal name and drop the keep marker's reason.

No breakage found in the other proposals carried out (F1, F2, F4, F6, F7, F8, F9, F10, F12, F5). For F5, the claim that the `go list` loads stay parallel holds: `callercoverage.go:257` and `deleteorder.go:150,344` act only on Delete cards, and no serial git leg runs a plan gate over a Delete card.

Throwaway repositories created: none.

Tool calls:
- grep over planglyph load gates and the goodplan Rename cards: my context lacked when `planGatePass` loads types and what the golden plan renames.
- `checkRenamePairShape` in `validate.go` and golden card 5: my context showed only grep hits, not the exemption or the whole card.
- `wc`/`grep` over loomcli test files and card 6: to check the cards 6–8 line budget after card 8's cut; it yielded no finding.
