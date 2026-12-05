---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

F1 is a `decision`-class finding held by the parent; it is left out.

- F2: `docs/overview.md` describes `loom fmt` through the language row, with the row-based refusals (commit `bc5d4df5e`).
- F3: `contracts/specs/loom-discussion-spec.md` names a source file of a language row with a glyph alphabet (commit `4f0722e47`).
- F4: `pattern/PATTERN-language-table.md` drops `internal/langtable` from the exempt set and says it needs no entry (commit `0b58fec38`).
- F5: `_lym/landing/summary.md` blast radius is `loom`; `lym loom validate-description` answers `ok: true`.
  The file lies under `_lym`, so no repository commit carries it.
- F6: `TestPlan_IsTestFileReadsItsRowsPatterns` is deleted, and its unknown-language row moved into the `ANameNoRowCarriesIsRefused` subtest (commit `471a5979d`).
  Red-checked: with `Plan.IsTestFile` in `internal/planparser/reviewclass.go` changed to `ok && row.IsTestFile(file)`,
  `TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet/ANameNoRowCarriesIsRefused` failed at `planlanguage_test.go:86` with `IsTestFile("src/lib.rs") = false; want true`.
  The break was restored and `git diff` showed only the intended changes.
- F7: `planFormat` refuses an extensionless file with a reason saying it has no extension (commit `a9add3283`).
  No test added; the review asks for none.

Gate: `lym gate test ./internal/planparser ./internal/loomcli --tier 0` passed, 2830 passed, 0 failed.
`lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, `contracts/stencils/loom/loom-rubric-plan-review.md:106` names "`.go` or `.cs`" as `Edit` card targets.
  Disputed, premise false: the line states a plan-review rule about card targets, not the citation glyph-unit rule F3 covers, and its extensions are examples.
  The consistency lens read the same line and judged it a different rule.
  No lens returned without a report.

## Disputed

- fix-affected-set finding on `contracts/stencils/loom/loom-rubric-plan-review.md:106`: ground `premise false`.
  The line is an illustrative parenthetical of a card-target rule; the fork's premise that it repeats the F3 citation rule is wrong.
  Evidence: `contracts/stencils/loom/loom-rubric-plan-review.md:106`, `contracts/specs/loom-discussion-spec.md:91`.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
