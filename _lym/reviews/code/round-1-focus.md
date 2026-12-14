---
round: 1
focus:
  - "Decision record, 'Formatters leave testdata fixtures alone': settle whether the reviewed range and the tree at HEAD meet it, looking at the formatters table and underTestdata in internal/sourceformat/format.go, their docs and tests, and the history of that file."
  - "Goal, scoping a Rust tier run by the plan's glyphs: trace a plan's card targets from the rust row (internal/langtable/languages.yaml, kind none) through the seeder to the rust-crates scope, and settle whether every target form (path, member glyph, self glyph, plan: handle, macro, a file not yet created or being deleted or renamed) selects the right crates, as Go's scoper would."
  - "Turning on glyph_alphabet: rust reaches every consumer of the glyph alphabet, not only the files in the diff: settle whether each one behaves correctly for Rust (resolve, enclosing declaration, delta, create and rename handles, re-sign, impl and trait owners), and whether any doc, stencil or message that lists the alphabets or says Rust has no glyphs is now stale."
  - "internal/planglyph/rust_attributes.go and the shared skipSpaceAndComments: settle whether they lex Rust heads correctly (nested block comments, doc comments, raw, byte and C strings, raw identifiers, character literals against lifetimes), and whether the rename in internal/planglyph/handle.go swaps the declared identifier, including for macros."
  - "internal/planglyph/glyphchain_rust_test.go and the new rows in handle_test.go and seed_test.go: settle whether each test checks what its name and comments claim, and whether the Rust behaviour the docs and the diff add is each covered."
---

Seed pass only: no verdict is implied by any entry. The areas come from the decision record's goal and its one later-added decision, read against the two commits in range.
