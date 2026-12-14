---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Every formatting kind would have carried the same skip value, so the `skip` field of `formatter` is removed and `Format` calls `underTestdata` itself, in place of adding the value to each `formatters` entry."
  - id: F2
    disposition: fixed-differently
    reason: "Added the proposed clause, and also dropped \"narrowing\" from the still-open list in the preamble and the index entry: commit 391b9a3e3 narrows a Rust hub's gate scope, so the clause beside that list would have contradicted it."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Code review round 1 — fixer report

## Changes

- **F1** (`1923f7443`): `Format` leaves a file of any language under a `testdata` directory alone.
  Updated the `Format` doc comment, `internal/sourceformat/doc.go` and `docs/languages.md`.
  The `TestFormat` row `FilesUnderTestdata_AreFixturesLeftAsTheyAre` now holds a Go and a Rust fixture.
  Red check: with the skip removed, it failed on the Go file being rewritten and on a "no rustfmt program is on PATH" note.
  This machine has no rustfmt, so the Rust rewrite itself was not observed.
- **F2** (`fc850a02f`): preamble outcome of `docs/research/harness-gap-survey.md` and its entry in `docs/research/README.md`.
- **F3**: added the formatter bullet and the test row to `_lym/landing/summary.md`.
  Also corrected the sentences there that the F4 and F5 changes made stale.
  `lym loom validate-description` passes.
- **F4** (`b92e89f49`): `rust_attributes.go` skips comments with its own skipper, which nests block comments.
  Red check: with the comment closing at the first `*/`, the new `TestRustAttributesEnd` row failed.
- **F5** (`b92e89f49`, `39ad2ff89`): `rustVisibilityEnd` moves the identifier search past `pub(…)`.
  Red check: with the call removed, `TestRustRenameDeclaration_KeepsAVisibilityPathHoldingTheName` failed,
  giving `pub(in crate::put) fn add(&self)`.

## Self-check

- fix-code-correctness, LOW, no test reaches the visibility skip: fixed, added the test (`39ad2ff89`).
- fix-code-consistency, LOW, the "Design decisions" bullet of the change description is stale: fixed.
- fix-proposal, LOW, no test fails without the visibility skip (same as the correctness finding): fixed by the same test.
- fix-proposal, LOW, "Merge danger" omits the formatter change: fixed, added a sentence there.

## Disputed

## Deferred

## Rulings
