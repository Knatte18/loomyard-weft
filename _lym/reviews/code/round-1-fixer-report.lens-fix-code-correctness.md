```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code through the code-correctness lens.

no findings

I ran one concrete input through each changed branch and found nothing wrong:

- **`CheckRulingsKept`:**
  - An identical record gives none, a dropped or changed block gives one finding each, and an added block gives none.
  - A malformed marker set in either record gives one finding per malformed record.
  - The decision-verb call site sits after the carry-over check, and a record with no rulings gives nothing, so ordinary replaces are unaffected.
- **`writeRulings` and `decisionRuleVerb`:**
  - A commit failure wraps `errRulingCommit`, and the commit case is tested first, so it keeps the fabric-commit way forward even when the commit error wraps `fs.ErrNotExist`.
  - A malformed marker set from `WriteRuling` reaches `decisionWayRuleWrite`, and a missing record keeps the no-record text.
  - `arbiterRulingRecorder` only passes the error through, so the shed-layer wrap is unchanged.
  - Trimming `finding` once makes `rulingID` and the stored `Finding` agree. In the `ParentRulesOnAClosedScope` row, the `" D2 "` input fails with the untrimmed hash.
  - The open-scope message formats as "the run stands at Code-Bouncer, where the task's scope is open; …", and `cmp.Or` covers the empty row.
- **`ReadArbiterVerdict`:**
  - `ruledAt` keys on the trimmed finding, so `" D1"` and `"D1"` are refused. That is stricter than `SettleRulings`' untrimmed key, which cannot collide in any case the reader lets through.
  - The follow-up check order is unchanged.
  - A blank label and a duplicate finding each hit their own branch.
- **`parentReviewWayDecision`:** the format string takes `%s` for the slug, `%s` for the person, then `%[1]s` for the slug again. The arguments line up, and `go vet` passed.
- **Tests:**
  - The parent's red-check run showed these failing with the code broken: `TestCheckRulingsKept`, the `RulingDropped` replace row, the two `TestReadArbiterVerdict` rows, the ruling rows of `TestArbiterVerb_RecordsNotesAndRulings`, the `MalformedRulingsSectionNamesNoCommit` row and the narrowed section check.
  - In the arbiter rows, `filed[0]` is read only when `recordErr` is nil, where one note is filed, so there is no index panic.
  - The replace refusal loop compares against `base`, which is the right baseline for the new row.

Two things I saw outside the lens, neither a regression. In `answerRoute`, an empty `b.cfg.Slug` renders a double space in "decision rule  --by parent". The neighbouring lines already do the same. The `cmp.Or(currentRow, "no row")` fallback in the open-scope refusal has no test row.

Throwaway repositories created: none.
Further tool calls: none, since my context already held every changed file.
