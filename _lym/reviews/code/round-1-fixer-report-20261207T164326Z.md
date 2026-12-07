---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The row asserts Whole and the reason's opening, cannot read web/missing.json: , instead of the whole text with {worktree} substituted. The tail is the system's error text and native path (tsconfig.go:131), which differ on Windows."
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: added `TestDeriveCards` to `internal/typescriptimpact/derive_test.go`; `mathTests` is now package-level so both tests share it.
- F2: added the row `TsconfigExtendingAMissingFile_Whole` to `TestDeriveChanges`.
- F3: in `lex.go`, an unterminated template or block comment now lexes its opening as punctuation and reads what follows as code. The `lex` and `readTemplate` comments and the Bound paragraph of `doc.go` say so. Added a reader row for the backtick and one for `/*`.
- F5: corrected the none-kind seeding sentence in `internal/planparser/doc.go`.
- F6: corrected the Card seeds sentence in the change description; `lym loom validate-description` passes.
- F7: a dot that ends a spread no longer counts as a property access; added the `SpreadRequire` row.
- F8: corrected the empty-scope sentence in `internal/typescriptimpact/doc.go`.

`lym gate test ./internal/typescriptimpact ./internal/planparser` passed after the last change to behaviour.

The verify gate then failed `TestGofmt_ModuleFilesAreFormatted` on `internal/typescriptimpact/lex.go`, from the F3 edit.
`lym loom fmt` repaired it, a whitespace-only change committed under F3;
`./internal/typescriptimpact`, `./internal/testkit` and that gofmt test passed afterwards.

Red checks, each with the covered code broken and then restored:

- `TestDeriveCards/WorkspacesRoot_Whole` failed with `withTreeFallback` dropped from `DeriveCards`: it returned the four test files.
- `TestDeriveChanges/TsconfigExtendingAMissingFile_Whole` failed with the chain's reason swallowed in `newReader`, in both its first and its final form: it narrowed to three test files.
- `TestReader_Imports/StrayBacktickHidesNoLaterImport`, `UnterminatedBlockCommentHidesNoLaterImport` and `SpreadRequire` failed with the old lexer behaviour: each returned no import.
- The other two `TestDeriveCards` rows were not red-checked separately.

## Self-check

- fix-code-correctness, MEDIUM (the missing-tsconfig row pins Unix error text): fixed.
- fix-proposal, MEDIUM (the same defect): fixed, merged with the above.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
