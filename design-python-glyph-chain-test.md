# Glyph chain test for Python plans in planglyph

`python-glyph-chain-test` · Task · enhancement, quarry, parsers · running · Code-Burler-Review

## What was seen

`internal/planparser` tests how Python glyphs parse and seed (`TestCardPythonSeeds`, `TestPlanGlyphLanguage`),
but `internal/planglyph` has no Python case for the glyph chain:
quarry resolve, the plan gate, the done checks, drift and the scope guard.
Go and C# each have a chain test, `TestGlyphChain_CSharp` among them.

## Work

- Add one broad `TestGlyphChain_Python`, built like `TestGlyphChain_CSharp`, on a small Python fixture under `internal/planglyph/testdata`.
  It covers module and member glyphs, file glyphs, a handle and a rename through the same chain.
- One broad test, never one test per corner.
- Wait for the Python trial on the sandbox hub `pyt` to report:
  fold every glyph-chain fault it finds into this test's cases.
