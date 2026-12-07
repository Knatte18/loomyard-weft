---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The row is added as proposed, but its gap text and the cause behind it are not: RefScope gives `shapes#` no scope at all, not the directory `shapes`, since a Python glyph's UnitPath answers false. The dotted-module row's gap text carried the same false cause and is corrected too."
  - id: F3
    disposition: fixed
---

## Changes

Commit `3fec8e1e9`, `internal/planglyph/glyphchain_python_test.go` (F1, F2):

- F1: the not-yet-built Create row drafts `plan:shapes.circle#draft`.
  The two module-function rename rows and the class rename row draft in the unit `shapes.geo.square`.
  The canonical check is anchored with backticks.
  The unverified fact holds: the plan gate moves a wrong-unit rename draft into the old glyph's unit, and every row's finding set is unchanged.
- F2: added the row "its package self glyph does not cover it" for `shapes#`.
  The review's unverified reading of [f] as this case is kept; the decision record names [e]+[f] together and defines neither alone.
- F2, fixed differently: both module self glyph rows now state that a Python unit is no path, so the glyph has no scope.
  `refUnit` (`internal/planparser/targetdirs.go`) returns not-ok when `UnitPath` does, and quarry's `glyph/unitpath.go` returns `ok=false` for Python.

`_lym/landing/summary.md` (F3, not committed):

- Dropped the defect count.
- Rewrote the `RefScope` bullet to the cause above, covering `shapes.circle#` and `shapes#`.
- `lym loom validate-description` passes.

Gate: `lym gate test ./internal/planglyph` passes at tier0 after the last edit.

Red checks, each with the break restored before the commit:

- `TestGlyphChain_Python`, canonical rows: with `CanonicalizeHandles` returning before `RewriteRefs`, every row that sets `canonical` failed on "card 1 lacks the canonical handle".
- `TestGlyphChain_Python`, scope-guard self glyph rows: with `refUnit` giving `shapes#` and `shapes.circle#` their real paths, both rows failed with `ScopeGuard files = []`.
  A first break in `RefScope`, past the `refUnit` return, left the `shapes#` row passing, which showed the review's cause false.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the records still name the old scope cause: deferred (below).
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

- Self-check LOW (fix-consistency): `_lym/discussion/decision-record.md` files [e]+[f] as RefScope "reading dotted module self glyphs as paths",
  and the review quotes follow-up note B5's Cause as a one-segment module reading as a directory.
  The code shows neither: a Python self glyph gets no scope.
  Closing it takes the run's parent correcting B5's Cause, so the follow-up task does not start from the wrong site.
  B5 itself was not read.

## Rulings
