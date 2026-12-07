## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): Trial report and the six Python gaps

Decision: The pyt trial reported no lym faults; its runs were darn and never ran the glyph chain, so there is nothing to fold in: hand off without trial cases. Leave faults [a]-[f] pinned as known gaps in TestGlyphChain_Python and fix none in this task. File each root cause as its own board note (kind note, labels bug plus parsers or quarry): [a]+[c] method Create head and re-sign without an Owner, [b] isInterfaceMethod on Python methods, [d] rejected Python handle named as Go, [e]+[f] ScopeGuard/RefScope reading dotted module self glyphs as paths.

Rationale: Full autonomy takes the narrower reading: the task is the test; the fixes touch other code and get their own runs.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - python-canonical-handle-check-cannot-fail (class design, severity MEDIUM, open in rounds 1)
  - python-package-self-glyph-gap-unpinned (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
