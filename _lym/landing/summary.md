# Plans cite Rust by glyph, and a Rust `--card` scope follows them

A plan for a Rust repository can now name items by glyph, not only by file path.
On a Rust hub, a `--card` gate call now starts from the file each glyph's unit names,
and narrows to the crates that file reaches, as it does for a card that names a path.
quarry v0.8.0 adds the `rust` glyph alphabet, whose unit is a `.rs` file's repository-relative path:
`src/ring.rs#` is the file, `src/ring.rs#Ring.push` a method of an `impl Ring` block,
`src/token.rs#Token.Display.fmt` a method of `impl Display for Token`, and `src/lib.rs#vec_of!` a `macro_rules!` macro.

## What changes

- **quarry pin** rises from v0.7.0 to v0.8.0 (`go.mod`, `go.sum`; `tree-sitter-rust` joins the indirect requirements).
  No caller of quarry needed adapting.
- **The `rust` row** in `internal/langtable/languages.yaml` sets `plan.glyph_alphabet: rust` and names plan kind `none`.
  A Rust plan therefore runs the glyph checks every alphabet shares, and no kind-specific checks.
  The `none` seeder seeds a glyph or `plan:` handle as the file its unit names when that file has a `.rs` extension,
  so `rustimpact.DeriveCards` gets a file for every such target.
- **`alphabetCodes`** in `internal/planglyph/alphabet.go` gains the `rust` entry:
  - a head's owner reaches `quarry.Name` as the glyph's owner chain dotted, trait qualifier included,
    since a Rust item's head never states its impl or trait block;
  - a re-sign is accepted when quarry names the target itself, since a Rust glyph carries no parameter list;
  - no unit holds a member through the self glyph alone, because a Rust unit is a path that a file scope covers.
- **Rust Rename heads** (`rustRenameDeclaration` in `internal/planglyph/handle.go`):
  the new head is the old head with its identifier swapped, searched past the head's leading outer attributes.
  quarry's head opens at the first attribute, and an attribute may hold the name too, as in `#[deprecated(note = "clear")]`.
  A macro's glyph name ends in `!`, which its `macro_rules! name` head does not write after the name,
  so the swap cuts the `!` from both names.
  `renameHeadFrom` gains a `nameSuffix` parameter for this; the Python and TypeScript callers pass none.
- **`internal/planglyph/rust_attributes.go`** (new) finds where the leading attributes end.
  It balances `#[ … ]` while skipping strings, raw strings, character literals and comments.
  The whitespace-and-comment skipper it shares with the TypeScript decorator scanner is renamed from `skipTypeScriptTrivia` to `skipSpaceAndComments`.
- **The glyph alphabet scan** now also flags `glyph.Rust` outside the alphabet registry and the plan kinds.
- **Docs:** `docs/rust-hub.md`'s scoper and plan sections, the `glyph_alphabet` key in `docs/languages.md`,
  and the `planparser` package doc.

## Design decisions

- The plan kind is `none`, not a Rust kind of its own, for the same reason as TypeScript:
  a Rust unit is a file, and the `none` seeder already seeds a glyph by that file.
  The Rust scoper reads files, not names, so nothing more is needed for a `--card` scope.
- The attribute scanner is hand-written rather than a Rust parser.
  It needs only the end of the leading `#[ … ]` groups, and quarry's head never holds a doc comment.
- The rust row still names no test-file patterns, since a Rust unit test sits in the source file it tests.

## Tests

- `TestGlyphChain_Rust` (new) runs rust plans over a fixture under `internal/planglyph/testdata/rustchain`.
  It covers resolve, both plan gates, done-checks, drift and the scope guard.
  Its resolve rows cover an impl method, a trait impl method, a struct, a function and a macro.
  It renames a method, a method whose attribute holds its name, and a macro.
- `TestRustAttributesEnd` (new) pins where a head's leading attributes end.
- `TestCardSeeds` seeds a Rust path, member glyph, trait impl glyph, file self glyph and `plan:` handle by their file.
- The language table, alphabet coverage and alphabet scan tests cover the `rust` row.
  `TestPlanGlyphLanguage` takes another unknown language for its opt-out row, since `rust` now names an alphabet.

## To check by hand

- The glyph chain rows predict quarry v0.8.0's answers for Rust from its documentation;
  a failing row there points at a mismatch with quarry's Rust naming.
- `rustAttributesEnd` takes a `'`, one character and a `'` as a character literal, and any other `'` as a lifetime.

## Merge danger

The quarry bump touches every glyph parse and lookup in every language, and the rust row's alphabet turns on plan checks for Rust hubs.

**Door:** two-way
**Blast radius:** plans
