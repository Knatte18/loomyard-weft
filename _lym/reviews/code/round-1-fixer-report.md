---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "refUnit and RefFile changed as proposed, but RefCovers now reads an unparsed glyph by its spelling through comparedScope. The proposal alone would drop the batch boundary between a card writing such a ref and a later card deleting it or a directory it is spelled under (internal/batcher/boundary.go conflictsWithEarlier)."
  - id: F4
    disposition: fixed
---

## Changes

- F2 (`e9f805984`): the `TestPeakContext` unparsed-symbol subtest creates `src` under its temp root.
  Red check: with the `UnparsedGlyph` guard removed from `refUnit`, the subtest ran and failed on the open of the symbol path.
- F3 (`d9a4cbdf2`, `c95a73a44`): `refUnit` returns no unit for an unparsed glyph, and `RefFile` drops its own check.
  Fixed differently: `RefCovers` keeps the earlier spelling-as-path reading of such a ref, which the proposal would have removed.
  `TestRefCovers` gains rows for a cover by the same ref and by a directory.
  Red check: with the unparsed branch removed from `comparedScope`, both rows ran and failed.
  The unverified fact: the existing tests of the batcher and planparser packages pass.
  `_lym/landing/summary.md` is updated to match, and `lym loom validate-description` passes.
- F4 (`2362572ca`): both rune-boundary loops in `clipBytes` are bounded. No test added.

Gate: `lym gate test` on `internal/batcher`, `internal/planparser`, `internal/weaverengine`, `internal/loomshed`, `internal/planglyph` and `internal/gatecli` passed at tier0.
The last comment-only edit and `c95a73a44` were gated on `internal/planparser` and `internal/batcher`.

## Self-check

- fix-code-correctness, fix-code-consistency, fix-proposal (merged), MEDIUM and BLOCKING: a directory cover no longer reached an unparsed target. Fixed differently: `comparedScope` restores the reading for cover comparisons only (`c95a73a44`).
- fix-code-consistency, LOW: the change description was stale. Fixed.
- fix-code-correctness, LOW: a `none` plan spelling a Go symbol as `internal/a/x.go#Foo` no longer puts `./internal/a` in the card's test packages. Disputed, `every fix worse`: restoring it means reading the text before `#` as a path in `targetDir`, which is the defect F3 names and which gives the wrong directory for the `<dir>#<Type>.<Member>(...)` shape. `_lym/landing/summary.md` records that this text has no defined meaning under a language with no glyph alphabet.

## Disputed

No review finding disputed.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
