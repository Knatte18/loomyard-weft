# Card 1 — bullet-cut-short

**Create:**
- `plan:internal/discussionparser#CutShortBullets` -> `func CutShortBullets(record []byte, heading string) []string`
- `plan:internal/raddleparser#CheckBulletCutShort` -> `const CheckBulletCutShort = "bullet-cut-short"`
- `plan:internal/raddleparser#checker.cutBullets` -> `func (c *checker) cutBullets() []Finding`
- `plan:internal/raddleparser#TestCheck_BulletCutShort` -> `func TestCheck_BulletCutShort(t *testing.T)`

**Edit:**
- `internal/raddleparser#Check`
- `internal/discussionparser#TestSectionBullets`

**Extends:**
- `internal/discussionparser/doc.go`
- `internal/raddleparser/doc.go`
- `contracts/specs/raddle-proposal-spec.md`

**Uses:**
- `internal/discussionparser#SectionBullets`
- `internal/raddleparser#validBoard`

**Intent:**
Refuse a proposal whose decision record holds an Acceptance criteria or Open risks bullet that the record parser reads only in part.
A part carries such a bullet's cut text, and the exact-match checks `criterion-unknown` and `risk-unknown` pass it, so the part's record loses the rest of the rule.
This is the fault the study shows in `sandbox-closed-area-build` and `kde-window-placement`.

`discussionparser.CutShortBullets` sits beside `SectionBullets` in `partsplice.go`, since `internal/discussionparser` is the decision record's sole parser.
It returns the text `SectionBullets` returns for each bullet of the section whose item goes on past what `SectionBullets` reads, in section order.
A bullet goes on when the first non-blank line after its last read line lies inside the section and starts with a space or a tab.
That covers a continuation paragraph or nested list after a blank line, and an indented fenced block, which `SectionBullets` ends the bullet at.
An unindented line after a blank line is a new paragraph of the section, not the bullet's, and cuts nothing.
A section with no cut bullet, or a record without the section, returns none.
Lines in a `<!-- lym:carry-over … -->` block are skipped exactly as `SectionBullets` skips them.

`raddleparser` adds `CheckBulletCutShort` to its check names.
`checker.cutBullets` returns one finding per cut bullet of `## Acceptance criteria` and of `## Open risks`, whether or not a part carries it, since every such bullet must be carried or settled.
Its detail names the section and the bullet's read text, then the way forward:
ask your parent to replace the record so the bullet's whole text stands in one block with no blank line or fenced block inside it, then run `lym loom raddle-propose` again.
`Check` appends these findings right after `coverage`'s.
The gate, `raddle-propose`, `raddle-approve` and Raddle-File's pre-filing check all run `Check`, so each refuses such a proposal.
The input that reaches the finding: a record whose Open risks bullet is followed by a blank line and an indented line before the next bullet, with every other check passing.

Tests, all tier0:
- `TestSectionBullets` gains a `wantCut` column, nil in every existing row, asserted against `CutShortBullets` beside the existing assertion.
  New rows: a bullet followed by a blank line and an indented paragraph, cut;
  a bullet followed by a blank line and an indented nested bullet, cut;
  a bullet followed by a blank line and an unindented paragraph, not cut.
  Each new row also states what `SectionBullets` returns for it, which this card does not change.
- `TestCheck_BulletCutShort` checks `validProposal` under `validBoard` against the fixture record with its `Risk one` bullet followed by a blank line and an indented line.
  It wants exactly one `bullet-cut-short` finding, whose detail holds `Open risks`, `Risk one` and `ask your parent`.
  `TestCheck`'s valid row already shows a record with no cut bullet gives none.
  The record is built inside the test, since `TestCheck`'s positional rows take no record.
These rows add well under 0.1 seconds to one tier0 run.

`discussionparser/doc.go` gains a sentence on `CutShortBullets`;
`raddleparser/doc.go` gains one saying Check refuses a criterion or risk bullet the record parser reads only in part.
The spec's `## Checks` list gains `bullet-cut-short` after `criterion-unknown`, `risk-unknown`.

**ImpactSummary:** `Check` gains one finding kind that only records with a loose or nested-block bullet in those two sections reach; `TestSectionBullets` gains a column and rows.
