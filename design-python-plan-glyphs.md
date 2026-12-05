# Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope

`python-plan-glyphs` · Task · feature, quarry, parsers, loom, webster, gate · draft

Decision record: [Sketch](decision-python-plan-glyphs.md)

Depends on: [`python-farm-deps`](design-python-farm-deps.md), [`quarry-v050-tagged`](design-quarry-v050-tagged.md)

Filed from the Sketch `python-support`.

Takes: D9 whole, built only once quarry tags v0.5.0 with the Python alphabet: go.mod takes quarry v0.5.0; plan language python and .py evidence in planparser's language-mismatch check; planglyph's method check for func ( limited to Go; loomshed's citation check testing .py paths and Python glyphs; Python card seeds; scope card under the python scoper deriving from the seeds with pythonimpact's closure in place of python-scoper's diff fallback; every .go- or .cs-keyed plan check it touches (planglyph's plangate, languagemismatch and resign, planparser's glyphref and validate, batcher's boundary, runplan's postbatch) reading a language table row. The record's D9 criterion describes the Sketch's run; this task's acceptance criteria are the ones D9's text names: a tier0 plan-validation test accepting a python plan whose cards cite .py files and Python glyphs and flagging a .py card under a go plan as a language mismatch; tests that the record citation check resolves a Python glyph and that card scope under the python scoper derives from the card seeds; a test that no Go func ( check fires on a Python method.
Delivers: A python plan's cards cite Python code by quarry's glyphs, pass the plan gate, and scope their gate runs by card.
Exports: the plan language table row for python

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/planglyph (about 250 changed lines)
- internal/planparser (about 250 changed lines)
- internal/loomshed (about 40 changed lines)
- internal/batcher (about 20 changed lines)
- internal/runplan (about 20 changed lines)
- internal/gatecli (about 150 changed lines)
