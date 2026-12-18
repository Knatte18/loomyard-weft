```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every branch the diff adds or changes in `namedByAmendment` and found no correctness defects.

**Cases run** (code at `internal/burlerengine/roundcheck.go:358-390`, `containsToken` at `:394-410`):

1. **Padded stem, `06-card-slug`.** rest is `-card-slug`, number is `06`, unpadded is `6`. The names are `06-card-slug`, `6-card-slug` and `card-slug`. Text holding `6-card-slug` matches as a whole token. Correct.
2. **Stem with no leading zero, `14-card-slug`.** unpadded equals number, so nothing is added. The names stay `14-card-slug` and `card-slug`, the same as before the diff. Correct.
3. **All-zero number, `00-slug`.** unpadded is empty, which the `!= ""` guard catches. No `-slug` or empty-prefix name is produced, and `slug` is still added. Correct.
4. **Stem that is only digits, `06`.** rest is empty and unpadded is `6`, so `6` is added. The `minAmendmentStemLength` loop at `:381` then drops it, so it can never match. `CutPrefix` finds no `-`. Correct.
5. **Short slug at the length limit, `06-ab`.** `6-ab` has length 4, so it passes the minimum and is checked as a whole token. `ab` has length 2 and is skipped. The minimum applies to the new name exactly as it does to the other names. Correct.
6. **Stem with no digits, `card-slug`.** rest equals stem, so the block is skipped and the name is `card-slug` alone. Correct.
7. **Triple padding, `006-card-slug`.** Only the fully trimmed `6-card-slug` is added, not `06-card-slug`. Plan cards are padded to two digits, so this does not matter in practice. Correct.
8. **False match across cards, `6-…` against `16-…`.**
   - File `06-card-slug.md` with text `16-card-slug`: `6-card-slug` is found at offset 1, but the `1` before it is an identifier character, so it is rejected. `card-slug` is preceded by `-` and rejected too. Result: false. Correct.
   - File `16-card-slug.md` with text `6-card-slug`: the names are `16-card-slug` and `card-slug`. The first is absent, and the second is preceded by `-`. Result: false. Correct.
9. **Token end with punctuation.** Text `6-card-slug.md` or `6-card-slug.`: the `.` after the name is not an identifier character, so it matches. This is the same behaviour the existing names already had. Correct.
10. **New test row, `roundcheck_test.go:200`.** Before the diff, the names for `06-card-slug.md` were `06-card-slug` and `card-slug`. In `Amend plan card 6-card-slug to name the retry.`, `card-slug` is preceded by `-`, so the row would have been refused with "does not list". The row therefore fails without the code change and passes with it. Correct.
11. **Error paths.** The changed branch makes no call that can fail: `strings.TrimLeft` and the slicing are total, because rest is a suffix of stem. Nothing is swallowed and no state is left behind.

Findings: none.

Tool calls: none. Context already held the function, `containsToken`, the test rows and `IsNonCardFileName`. I created no throwaway repositories.
