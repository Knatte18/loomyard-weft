---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/burlerengine/doc.go:369
    summary: The package doc still describes the amendment match as the card file's stem with or without its leading number, omitting the new spelling with the number's zero padding dropped (6-card-slug for 06-card-slug.md).
    fix: "In internal/burlerengine/doc.go, replace the line `// The match is the file's stem, with or without its leading number, as a whole token of the entry.` with `// The match is the file's stem, that stem with its number's leading zeros dropped, or the stem without its leading number, as a whole token of the entry.`"
---

### [LOW] Package doc omits the unpadded spelling of a card's stem

**Location:** `internal/burlerengine/doc.go:369`

**Issue:** The package doc names two spellings that exempt a plan card from the changed-file rule: the stem, and the stem without its leading number.
After the diff, `namedByAmendment` (`internal/burlerengine/roundcheck.go:352-376`) also matches the stem with its number's zero padding dropped.
The package doc now describes fewer matches than the code makes.

## Rejected

None.

## Holistic review

- Fasit: the board entry asks that `6-slug` and `06-slug` name the same card.
  The new name `unpadded+rest` at `roundcheck.go:372-375` does this, and the new test row fails without the change: `card-slug` sits after a `-` in `6-card-slug`, so before the diff no name matched.
- Focus 1: `00-slug` produces no unpadded name because of the `unpadded != ""` guard, and `14-slug` produces none because `unpadded == number`.
  The `minAmendmentStemLength` loop runs over every name, so it applies to the new name too.
- Focus 2: `6-card-slug` inside `16-card-slug` is rejected by `containsToken`, since `1` is an identifier character.
- Focus 3: the new row fails at the review base.
  The refusal rows `NewBlockingOnACardNoAmendmentNamesIsRefused` and `NewBlockingOnACardWhoseSlugIsInsideALongerNamedSlugIsRefused` use stems with no leading zero, so the diff leaves them unchanged.
- Focus 4: the doc comment's three spellings match the code.
  The all-zeros case is left out, but no plan card uses it in practice.
- The commit's `Root-Cause:` trailer names the defect that the diff removes.
  The summary's `two-way` / `burlerengine` merge danger holds, since the change only widens an exemption inside this package and changes no record format.
- The new test is a row in the existing table test, as the test-economy rule asks.
