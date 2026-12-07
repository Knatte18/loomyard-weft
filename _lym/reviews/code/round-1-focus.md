---
round: 1
focus:
  - "internal/planglyph/glyphchain_python_test.go against TestGlyphChain_CSharp: which legs of the chain (resolve, plan gate, dispatch, done-checks, drift, scope guard) run for module glyphs, member glyphs, file glyphs, a handle and a rename, and is any leg the entry asks for missing?"
  - "Rows carrying `gap`, and rows that pin a surprising result without one: does each asserted finding set follow from the defect the gap text names, as the production code in internal/planglyph and internal/planparser reads, and does every known gap have a row that would change when it is fixed?"
  - "Rows with no expected findings (resolve found, canonical handle, done-check pass, re-sign validates clean, drift rewrite): would each fail if the glyph or build edit under test were not handled, or can it pass vacuously, for example through the `strings.Contains` check on the canonical handle or an unasserted skip of DoneChecks?"
  - "_lym/landing/summary.md against the diff: check the count of pinned defects against the list that follows it, the follow-up filing claim, and the comparison with the Go shape table."
  - "applyEdits moved from glyphchain_integration_test.go to glyphchain_helper_test.go: is behaviour unchanged, do the build tags and imports of both files still fit it, and do the comments on the moved and remaining functions follow the repository's conventions?"
  - "The new untagged test and its fixture: does it fit the repository's constraints on test tiers (tiergate use, filesystem copies, quarry calls in an untagged test)?"
---

The decision record amends the entry: no trial cases are to be folded in, and the Python gaps are pinned, not fixed.
