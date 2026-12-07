```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2/F3 change set.

1. **LOW.** `_lym/landing/summary.md`, "## The change", the `TestAlphabetCodes_CoverEveryTableAlphabet` bullet (line 26) was left stale by the F1 fix.
   It says the test "fails when the shipped language table names a glyph alphabet that has no entry".
   The test now also fails for an entry that leaves a field unset, as the new doc comment in `alphabet_test.go` states ("has no code or only part of it").
   The fixer edited this file only on the Blast radius line.

No other disagreement found. The mentions of `alphabetCodes` in `doc.go`, the `handle.go` header and `PATTERN-language-table.md` still hold. The grep showed no other copy of the old rejected-handle wording in Go or markdown files outside the excluded records.

Tool calls:
- One grep for `alphabetCodes`, the test name and the old finding wording across `.go` and `.md` files: my context lacked the sibling mentions in `doc.go` and `pattern/`.

No throwaway repositories created.
