```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes by hand on one concrete input. I found no BLOCKING or MEDIUM defect, two LOW findings and one NIT.

**Functions and branches, the case run, and the result**

- **`rustAttributesEnd`** (`internal/planglyph/rust_attributes.go`):
  - `""` returns 0. Correct.
  - `"#[a("` returns `len(head)`. Correct.
  - `"#![allow(x)] fn f"`, an inner attribute: not `#[`, so it returns 0. Correct, since only outer attributes lead a head.
  - `"/// d\n#[inline] fn f"` returns the offset of `fn`. Correct.
  - `"#[a] /* x /* y */ z */ fn f"`, a nested block comment: it stops at `z */ fn f`. Wrong offset, see F1.
- **`skipRustAttribute`**:
  - `"#[x(a[0])]"` balances through depth 2. Correct.
  - A string ending in a lone `\`, as in `#[x("\` — the escape steps past the end and it returns `len`. Correct.
  - `#[x(/* ] */ y)]` skips the comment. Correct.
  - A nested `/* /* */ ] */` inside an attribute: the `]` after the first `*/` closes the attribute too early. Wrong, F1.
- **`skipRustString`**:
  - `r#"a"]"#`: one hash, then `r`, so it is raw and ends at `"#`. Correct.
  - `br"x\"`, a raw byte string with no escape. Correct.
  - `"]\"]"`, an escaped quote. Correct.
  - `c"x"` and `cr#"x"#`. Correct.
- **`skipRustQuote`**:
  - `']'` returns past the closing quote. Correct.
  - `'\''`: `skipPast` from the byte after the escape finds the closing quote. Correct.
  - `'\u{5d}'`. Correct.
  - `'é'`, a 2-byte rune. Correct.
  - `'a&gt;`, a lifetime, returns past the `'` alone. Correct.
  - `'` at the end of the input: the rune size is 0, so it returns `next`, which is `len`. Correct.
- **`renameHeadFrom`, with the new `nameSuffix` parameter** (`internal/planglyph/handle.go`):
  - Macro `cart_of!` renamed to `plan:…#basket_of!`: `HandleIdentifier` returns `basket_of!` (`planparser/handle.go:118`). Both names are trimmed, and the swap in `macro_rules! cart_of` hits the name. Correct.
  - New handle with no `!`: the trim is a no-op and quarry names the result `basket_of!`, which canonicalization rewrites. Correct.
  - Python and TypeScript callers pass `""`, and `TrimSuffix(x, "")` returns `x`. No change in behaviour.
- **`rustRenameDeclaration`**:
  - `#[deprecated(note = "clear")]\npub fn clear(&amp;mut self)`: the search starts at `pub fn`. Correct.
  - Trait method `fn fmt(&amp;self, f: &amp;mut fmt::Formatter) -&gt; fmt::Result`: the first whole `fmt` is the declared name. Correct.
  - `pub(in crate::add) fn add`: the first whole `add` is the one inside the visibility path, so the wrong token is swapped. See F2.
- **The `glyph.Rust` entry in `alphabetCodes`, `dottedOwner`, `resignNamesTarget` and `noUnitHold`**:
  - `Cart.Display.fmt` gives the owner `Cart.Display`, matching what `declarationOwner` passes to `quarry.Name`. Internally consistent; whether quarry accepts it is the gate's to show.
  - Re-sign `Cart.add` is accepted only when the result's ID equals the target's. Correct.
- **`skipSpaceAndComments`**: a pure rename of `skipTypeScriptTrivia`, every call site updated. No change in behaviour.
- **The seed path, `seedByPath` → `refUnit` under the rust plan** (`targetdirs.go:398`, `seed.go:69`):
  - `src/ring.rs#Ring.push` gives the unit `src/ring.rs` from a glyph; `.rs` is a source extension (`languages.yaml:318`), so it seeds `File`. Correct.
  - `plan:src/ring.rs#draft` takes the handle body and seeds `src/ring.rs`. Correct.
  - `crates/ring/src#` seeds no `File`, so `DeriveCards` runs whole. Safe but coarser than Go's scoper; not a defect.
  - A Rename to a file that does not exist yet: `DeriveChanges` maps it to members by path with no stat (`rustimpact/derive.go:106`). Correct.

**Findings**

- **F1** — LOW, design, `internal/planglyph/rust_attributes.go` (`skipRustAttribute`, and `rustAttributesEnd` through `skipSpaceAndComments`, `typescript_decorators.go`): Rust block comments nest, but `skipSpaceAndComments` ends a block comment at the first `*/`.
  - Inside an attribute, a `]` in the rest of a nested comment closes the attribute too early.
  - Between attributes, the scan stops inside the comment, so the identifier search can swap a copy of the name in that comment text.
  - Evidence: the `/*` case calls `skipPast(source, at+2, "*/")` (`typescript_decorators.go`, the `skipSpaceAndComments` body).
- **F2** — LOW, design, `internal/planglyph/handle.go` (`rustRenameDeclaration` → `renameSignature`): the search past the attributes swaps the first whole occurrence of the name.
  - A Rust visibility path such as `pub(in crate::add) fn add` holds the name before the declared identifier.
  - The rename becomes `pub(in crate::put) fn add`, and quarry then predicts the wrong glyph.
  - Evidence: `renameSignature` skips only a Go `func (` receiver (`handle.go:68-83`).
- **F3** — NIT, design, `internal/planglyph/rust_attributes.go`, `skipRustQuote`: a `'` followed by one character and a `'` is always read as a character literal.
  - The summary's "To check by hand" section names this choice, and valid Rust attributes do not hit the ambiguity. Recorded so the handler knows it was traced; no change asked.

**Tool calls**

1. Read `HandleIdentifier` (`planparser/handle.go`) and `refUnit` (`planparser/targetdirs.go`): my context lacked the definitions of what the new handle name and the seed's unit resolve to.
2. Read `deriveFromWorkspace` and `DeriveChanges` (`rustimpact/derive.go`) and the rust row's `source_extensions`: my context lacked how a seeded file that does not exist yet is mapped to crates.

I created no throwaway repository.
