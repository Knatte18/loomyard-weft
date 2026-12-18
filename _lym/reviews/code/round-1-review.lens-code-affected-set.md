```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the `namedByAmendment` change forces outside the lines the diff touches.

**Per change, the set found, covered or not**

1. **`namedByAmendment` now also matches the unpadded spelling (`6-card-slug` for `06-card-slug.md`).**
   - Callers at `internal/burlerengine/roundcheck.go:291` (the prior-finding carry rule) and `:331` (the new-finding changed-file rule): covered. Both take the bool as it is, and only the set of matches grows.
   - The `AmendingTexts` writer at `internal/shedadapters/doc.go:237` and the prompt rendering at `internal/burlerengine/prompt.go:570-605`: covered. They are not affected, since the format of the texts is unchanged.
   - Package doc `internal/burlerengine/doc.go:368-370` describes the match as "the file's stem, with or without its leading number". It does not mention the stem without its number's zero padding: **not covered** (F1).
   - Stencils `contracts/stencils/burler/burler-step-review.md:60` and `contracts/stencils/burler/burler-review-format.md:110` say only "a card … names". They do not name the spellings, so they stay correct: covered.
   - `contracts/orchrole/role-run-calls.md:89` asks the parent to name each card "by slug as well as number". That stays true and becomes more forgiving: covered.
   - Test `TestCheckReviewRound` gets the new row at `roundcheck_test.go:200`: covered.
2. **The `namedByAmendment` doc comment is rewritten for three spellings.** No other doc restates that comment, apart from `doc.go` above.
3. **PATTERN rules.**
   - No declared PATTERN changes are listed, so nothing needs to land.
   - The diff touches no stencil, PATTERN file or `doc.go`.
   - `PATTERN-code-conventions` asks for a name that can go stale to be one named constant. The `"0"` and `"0123456789"` literals are character sets, not stale names: no finding.
4. **Commit message.** The `Root-Cause:` trailer names the defect the diff removes. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: covered.

**Findings**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `internal/burlerengine/doc.go:369`
  - Summary: the package doc still describes the amendment match as the file's stem "with or without its leading number". It omits the new spelling with the number's zero padding dropped (`6-card-slug` for `06-card-slug.md`), so it no longer covers every match `namedByAmendment` makes.
  - Evidence: `internal/burlerengine/doc.go:368-370` against `internal/burlerengine/roundcheck.go:352-376`.

I created no throwaway repositories.

Tool calls:
1. Grepped the repo's `.md` files and the Go code for readers of `AmendingTexts` and for amendment wording, because the manifest held no docs, stencils or other readers.
2. Read `internal/burlerengine/doc.go:360-375`, the three stencil and role files' amendment lines, and `internal/burlerengine/prompt.go:570-605`, to check whether each still describes the match correctly.
