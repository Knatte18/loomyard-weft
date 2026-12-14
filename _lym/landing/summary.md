# Cite Rust code by glyph in plans, through quarry v0.8.0

A Rust plan can now name declarations by glyph, such as `src/shop/cart.rs#Cart.add`, and not only files by path.
Before, the `rust` row named no glyph alphabet because quarry parsed no Rust, so a Rust plan ran no glyph check.
quarry is bumped to v0.8.0, which parses Rust, and `languages.yaml` gives the row `glyph_alphabet: rust` and `kind: none`.

What changes for a Rust plan:

- It runs the glyph checks every alphabet shares: resolve, both plan checks, done-checks, drift and the scope guard.
- A glyph's unit is the file's repository-relative path, so `src/ring.rs#` is the file itself.
  Owners are inline modules, traits and `impl` blocks, as in `src/token.rs#Token.Display.fmt`,
  and a macro's name keeps its `!`.
- A `--card` test scope starts from the file a glyph names, as it does from a path, and narrows to the crates reached.

Because the row now has an alphabet, a plan of another language whose targets are all in `.rs` files
is refused with `plan-language-mismatch`.

The format step now leaves a file of any language under a `testdata` directory as it is, not only a Go file.
The new Rust fixtures are thereby left as committed, and a branch whose only Rust files are fixtures needs no `rustfmt`.

## Design decisions

- A Rust declaration head opens at its outer attributes, and a restricted visibility such as `pub(in crate::add)`
  can hold the same word as the item's name.
  A rename therefore searches for the identifier only past both, in `internal/planglyph/rust_attributes.go`,
  which handles nested block comments, raw strings, character literals and lifetimes.
- A macro's glyph ends in `!` but its `macro_rules!` head does not write it after the name,
  so the rename strips the suffix from both names before swapping them.
- The `testdata` skip moved out of the per-formatter `skip` field into `Format` itself.

No rename tool ships for Rust, and the row still names no test-file patterns.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
