---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A lone trailing comma stays code in Rust tuples, where `(a,)` differs from `(a)`, and in TypeScript type parameters, where `<T,>` differs from `<T>` in a .tsx file. In the spec the hand formatting is a step of its own after the last check, since step 5 runs check after every correction."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The checker puts back every change of code that no formatter would make, so a later checker keeps the hand formatting an earlier one kept."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1: `isLayoutComma` in `internal/rewriteengine/grammar.go` drops a trailing comma from the code text for Rust and TypeScript,
  except in Rust macro token trees and in the lone-element kinds above.
  Step 6 of `## A checker` covers a file whose formatter would change code.
- F2: rustfmt runs once per file on the file's text, from the file's directory (`internal/sourceformat/rustfmt.go`),
  so the modules a file declares are left alone and a nested `rustfmt.toml` applies.
  `doc.go`, `docs/rust-hub.md` and `docs/languages.md` say so.
- F3, F4, F7, F8: `contracts/specs/rewrite-coordinator-spec.md`.
- F5: the `gate.format` descriptions in `internal/gateslot` and `docs/overview.md`.
- F6: `formatterOf` notes each fixture under `testdata`; the check help and step 4 say what a note names.
- F9: doc comments in `contracts/stencils/stencils.go` and `contracts/specs/specs.go`.

Commits: 814dd5594 (F2), b5eda2a96 (F5), 26a29a98b (F9), e8bf5063c (F1, F3, F4, F6, F7, F8), 190b64fad (self-check).

Red checks, each run through `lym gate test --tier tier0` and then restored:

- `TestFormat/RustFiles_RewritesOnlyTheGivenOnes_UnderTheNearestConfig`, with standard input turned off:
  failed, `algo.rs` was rewritten and the note differed.
  The farm machine has no rustfmt, so the gate runs this case on this machine.
- `TestCommentsOnlyTellsCommentsFromCode`:
  with the layout comma rule inverted, the TypeScript and Rust comment cases failed;
  with the macro and tuple kinds removed, `m!(a, b)` and `(u8)` read as comments;
  with the type parameter kind and the elision guard removed, `<T>` and `[]` read as comments.

Not verified: prettier is not installed, so that it drops a trailing comma as rustfmt does rests on its documented behaviour.

## Self-check

- fix-code-consistency, MEDIUM, step 4 also took the files step 6 formats: fixed.
- fix-code-consistency, LOW, header of `format_test.go` out of date: fixed.
- fix-code-correctness, LOW, the timeout could wait for a proxy's child: fixed, with `cmd.WaitDelay`.
- fix-code-correctness, LOW, a lone `<T,>` in .tsx read as layout: fixed.
- fix-code-correctness, LOW, the elision test passed without the guard: fixed.
- fix-proposal, MEDIUM, no safe way to format a Rust file by hand: fixed.
- fix-proposal, MEDIUM, the gate subagent could rewrite Rust modules: fixed, it now follows step 4.
- fix-proposal, LOW, a later checker would undo a kept formatting: fixed.
- fix-proposal, LOW, `<T,>` in .tsx: fixed, the same defect as the correctness finding.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
