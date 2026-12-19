```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F13 proposal that was carried out in card 15.

No BLOCKING or MEDIUM findings.

**LOW:** the `pattern-entry-line-cap` bullet in card 15 sits under "asserts the same text from a literal", but the deleted case does not take its cap or its length from literals.
- **Evidence:** `validate_test.go:2625` sets `limit := pattern.MaxEntryTextChars`. Its rows build `limit+1` and `limit+5` inputs, and it checks `fmt.Sprintf("over the %d cap", limit)`.
- **What goes wrong:** taken literally, the bullet makes the new table repeat the cap's number. A later change to the constant would then break the test.
- **Suggested wording:** say that the cap and the lengths derive from `pattern.MaxEntryTextChars`, as the deleted test does.

Outside my lens, noted only: the doubled-hash `glyph-malformed` case (`validate_test.go:2427-2432`) asserts that four other checks stay silent. It does so on a malformed input, so card 15's silent-row rule, which covers accepted inputs only, does not keep it.

Tool calls: none.
