---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The scan also skips comments among the decorators, an export or export default keyword before a decorator, type argument lists and regular expression literals; the proposed scan (decorator name, parentheses and strings) would still search inside those, or miscount a parenthesis in a regular expression."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Same content, written as separate sentences: the proposed one-line wording runs past the comment line limit."
---

## Changes

- F1: `renameSignature` finds the old name through `indexIdentifier`, where letters, digits, `_` and `$` are identifier runes; `identifierMatcher` and `identifierPattern` are deleted.
  Added `$` rows to `TestRenameSignature` and a `items$` rename row to `TestGlyphChain_TypeScript` with its fixture method.
- F2: the `typescript` alphabet uses `typeScriptRenameDeclaration`, which searches past `typeScriptDecoratorsEnd` (new file `internal/planglyph/typescript_decorators.go`).
  Both it and `headRenameDeclaration` go through `renameHeadFrom`, and the status-vocabulary allowlist key follows.
  Added a decorated-method fixture and row, and `TestTypeScriptDecoratorsEnd`.
- F3: `_lym/landing/summary.md` spells `src/shop#`.
  The description also states the new rename matching and tests; `lym loom validate-description` passes.
- F4: the seed row and its want spell `src/lib#`.
- F5: the `planparser` package doc says a none-kind hub also seeds by glyph or `plan:` handle.

Gate: `lym gate test ./internal/planglyph ./internal/planparser` (tier0) passes; comment lint passes.

Red checks:
- `TestCardSeeds`: with `seedByPath` changed to seed a directory self glyph as a file, the TypeScript row failed on `src/lib#`.
- With the old `\b` match restored and `typeScriptDecoratorsEnd` returning 0: the new `TestRenameSignature` rows failed (no match, and the wrong occurrence), the `items$` row reported `rename-old-unresolved`, the decorated row kept `Cart.clear`, and the `TestTypeScriptDecoratorsEnd` rows that expect a skip failed. Its two rows that expect no skip pass either way.

## Self-check

- fix-consistency, LOW, the description's test list lacked the new tests: fixed.
- fix-consistency, LOW, the `TestRenameSignature` doc did not cover the `$` rows: fixed.
- fix-code-correctness, LOW, the description claimed the rename matching for every alphabet, C# included: fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
