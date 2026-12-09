# Card 2 — part-size-checks

**Create:**
- `plan:internal/raddleparser#CheckCostLineSize` -> `const CheckCostLineSize = "cost-line-size"`
- `plan:internal/raddleparser#CheckDarnTooLarge` -> `const CheckDarnTooLarge = "darn-too-large"`
- `plan:internal/raddleparser#darnSizeCut` -> `const darnSizeCut = 2000`
- `plan:internal/raddleparser#changedLinesPattern` -> `var changedLinesPattern *regexp.Regexp`
- `plan:internal/raddleparser#checker.partSizes` -> `func (c *checker) partSizes() []Finding`

**Edit:**
- `internal/raddleparser#Check`
- `internal/raddleparser#TestCheck`
- `internal/raddleparser#validProposal`
- `internal/loomshed_test#validRaddleProposal`
- `internal/loomcli#raddleTestProposal`
- `contracts/stencils/raddle/raddle-template-agent.md`

**Extends:**
- `internal/raddleparser/doc.go`
- `contracts/specs/raddle-proposal-spec.md`

**Intent:**
Add two checks over each part's size, the sum of its `packages` sizes.

`cost-line-size`: a part's `cost_line` must state that sum as `<N> changed lines`, or `<N> changed line` for one.
`changedLinesPattern` matches a whole number, written plain or with comma thousands separators such as `1,500`, followed by one space and `changed line` or `changed lines`.
The check passes when any match in the line equals the sum, so a line may name other figures beside it, such as the darn cut.
It fails when no match equals the sum, both when the line states another count and when it states none.
The detail names the sum and the way forward: state the part's size in its cost_line as `<sum> changed lines`, then run `lym loom raddle-propose` again.
This stops the `wording` fault of `redundant-test-finder`, `fabric-single-repo-mode`, `hardener`, `code-review-result-checks` and `adopt-redesign`.

`darn-too-large`: a part whose recipe is `darn` and whose size is past `darnSizeCut`, 2,000 changed lines, fails.
A part of exactly 2,000 passes; an `arras` part has no cut here.
The detail names the size and the cut, and the way forward: cut the part at a seam into chained darns, or file it as `arras`.
This stops `motif-raddle-recipe`'s fault.

`checker.partSizes` returns both kinds, part by part in proposal order, and `Check` appends them after `costLines`'s findings.
Both run at every call of `Check`, filing included, since neither reads the board.

Fixtures whose cost lines state no size now break `cost-line-size`, so each states its size:
- `validProposal` in `internal/raddleparser/fixture_test.go`: each part's line becomes `10 changed lines; one part`.
- `validRaddleProposal` in `internal/loomshed/raddlecheck_test.go`, which `TestCheckRaddleProposal`, `TestNewRaddleGate` and `raddleFileProposal` read: the same.
  `raddleFileProposal`'s tapestry merge sums two packages to 20, but Raddle-File's tests stub the check, so its line needs no change.
- `raddleTestProposal` in `internal/loomcli/raddleverbs_test.go`: its part's line becomes `10 changed lines; one tapestry part`.
A grep for `cost_line` and `CostLine` over the repository's Go, JSON and YAML files finds no other proposal fixture.

`TestCheck` (tier0) gains rows:
- a cost line stating another count, one stating none, and a 1,500-line part whose line says `1,500 changed lines`, which passes;
- a darn part of 2,001 changed lines with a matching line, which fails `darn-too-large` alone;
- one of 2,000, which passes.
Its `SlugFiledTwice` row appends a part of size 1 with no cost line, so that part's line becomes `1 changed line`, keeping the row's one finding.
The rows add well under 0.1 seconds to one tier0 run.

The spec's `cost_line` key says the line states the part's size as `<N> changed lines`, N the sum of its package sizes.
Its `## Checks` list gains `cost-line-size` and `darn-too-large`, after `cost-missing`.
`raddleparser/doc.go` gains a sentence on the two size checks.
The stencil's darn bullet in Step 3 drops "about" from "about 2,000 changed lines" and says the proposal's checks refuse a darn past it.
Its last Step 3 bullet's first sentence becomes: a part's `cost_line` states its size as `<N> changed lines`, N the sum of the part's package sizes.

**ImpactSummary:** `Check` refuses a part whose cost line misstates its size or a darn past 2,000 lines; three test fixtures, one in each of raddleparser, loomshed and loomcli, state their size; the spec and the stencil say both rules.
