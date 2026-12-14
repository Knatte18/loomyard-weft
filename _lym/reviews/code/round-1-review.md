---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/sourceformat/format.go:51
    summary: The parent's added decision that every formatter kind skips files under a testdata directory is not built; only FormatterGoFormat skips them, so rustfmt still runs on the new Rust fixtures
    fix: "In internal/sourceformat/format.go, add `skip: underTestdata` to the FormatterRuffFormat, FormatterNodePackage, FormatterDotnetWhitespace and FormatterRustfmt entries of the `formatters` map (lines 52-55), so every kind that formats leaves a file under a `testdata` directory alone. Change the `Format` doc comment line 104 from \"So is a Go file under a `testdata` directory.\" to say a file of any language under a `testdata` directory is left alone, and change the doc comment of `underTestdata` (line 65) if it names Go. In docs/languages.md line 78 change \"That step leaves a Go file under a `testdata` directory as it is.\" to name a file of any language. In internal/sourceformat/format_test.go, extend the row `GoFileUnderTestdata_IsAFixtureLeftAsItIs` (lines 52-56) or its table with a file of a tool-backed kind under testdata, such as a misformatted `sub/testdata/a.rs` on a request whose row is rust, asserting the file is unchanged and no rewrite or missing-program note is reported for it; that such a row fails with the skip removed is unverified."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/harness-gap-survey.md:8
    summary: The diff gives Rust plan glyphs, a gap the harness-gap-survey study records (lines 218 and 274), but leaves the study's preamble outcome and its index entry unchanged, against PATTERN-research-preamble
    fix: "In docs/research/harness-gap-survey.md, extend the preamble's `outcome` (lines 8-13) with a clause that Rust plans now cite code by glyph through quarry v0.8.0's rust alphabet and a Rust `--card` scope follows them, keeping `status: open` and leaving the report body as it is. Make the same addition to the study's `Outcome:` line in docs/research/README.md (line 537), which must keep opening with `open;`."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The change description says nothing about formatters leaving testdata fixtures alone, the parent's added decision
    fix: "Once F1 is built, add a bullet to `## What changes` in _lym/landing/summary.md: every formatter kind in internal/sourceformat/format.go now leaves a file under a `testdata` directory alone, as the Go formatter already did, so the Rust fixtures need no rustfmt; and name the format_test.go row that pins it under `## Tests`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/rust_attributes.go#skipRustAttribute
    summary: Rust block comments nest, but the shared skipSpaceAndComments ends a block comment at the first `*/`, so a nested comment in or between attributes ends the attribute scan early
    fix: "In internal/planglyph/rust_attributes.go, add a Rust-only space-and-comment skipper that counts `/*` and `*/` depth, ending a block comment where the depth returns to zero, and call it in place of skipSpaceAndComments in rustAttributesEnd and skipRustAttribute; leave skipSpaceAndComments as it is for TypeScript, whose block comments do not nest. Add a row to TestRustAttributesEnd in internal/planglyph/handle_test.go with head \"#[a] /* x /* ] */ z */ fn clear()\" and want \"fn clear()\"."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/planglyph/handle.go#rustRenameDeclaration
    summary: The rename swaps the first whole occurrence of the old name past the attributes, which for a head such as `pub(in crate::add) fn add` is the path segment inside the visibility, not the declared identifier
    fix: "In internal/planglyph/handle.go, make rustRenameDeclaration start its search past a leading visibility: after rustAttributesEnd, skip spaces and a `pub` keyword followed, after optional spaces, by a parenthesised group up to its balancing `)`, and pass that offset as searchFrom to renameHeadFrom. A test row is optional; if one is added, a head `pub(in crate::add) fn add(&self)` renamed to put must give `pub(in crate::add) fn put(&self)`."
---

### [BLOCKING] The testdata skip for every formatter kind is not built

**Location:** `internal/sourceformat/format.go:51`

**Issue:** The decision record's `Added after Discussion (parent, 2026-12-14): Formatters leave testdata fixtures alone` asks that every formatter kind get the `underTestdata` skip `FormatterGoFormat` has, so the format step leaves the new Rust fixtures under `internal/planglyph/testdata` alone and a machine without rustfmt passes.
Neither commit in the range touches `internal/sourceformat`.
At HEAD, `format.go:51` gives only `FormatterGoFormat` `skip: underTestdata`; the Ruff, node-package, dotnet-whitespace and rustfmt entries (lines 52-55) carry none, so `Format` (line 117) still sends `internal/planglyph/testdata/rustchain/src/shop/*.rs` to rustfmt.
The `Format` doc comment (line 104), `docs/languages.md:78` and the only testdata row in `format_test.go` still describe the skip as Go-only.
Found independently by the code-scope and code-affected-set lenses and by the handler.

### [BLOCKING] The harness-gap study's outcome is not updated

**Location:** `docs/research/harness-gap-survey.md:8`

**Issue:** The study records that plan glyphs wait on a quarry release with the language's grammar (lines 218-219 and 274) and recommends Rust as the first language to add.
This diff delivers Rust plan glyphs, so it acts on the study.
`PATTERN-research-preamble` says a change that acts on a study updates its preamble and its index entry in the same change.
Neither the report's `outcome` nor its `docs/research/README.md` entry changes.
The study's earlier Rust-row change updated both, which supports reading this change as acting on it too.

### [LOW] The change description omits the formatter decision

**Location:** `_lym/landing/summary.md`

**Issue:** The description's `## What changes` lists no formatter or testdata change, so it neither reports the parent's added decision nor admits it is missing.
Once F1 is built, the description must name it.

### [LOW] Nested block comments end the Rust attribute scan early

**Location:** `internal/planglyph/rust_attributes.go#skipRustAttribute`

**Issue:** `skipSpaceAndComments` ends a `/*` comment at the first `*/` through `skipPast`, which is right for TypeScript but not for Rust, whose block comments nest.
For `#[a(/* /* */ ] */ x)] fn f`, the `]` after the inner `*/` closes the attribute too early; between attributes, the scan stops inside the comment, and the identifier search can swap a copy of the name in the comment's text.
The focus directive names nested block comments as a case to settle.
Nested comments inside a declaration head are rare, so the severity stays LOW.

### [LOW] A visibility path holding the old name takes the rename

**Location:** `internal/planglyph/handle.go#rustRenameDeclaration`

**Issue:** `renameSignature` skips only a Go receiver clause and then swaps the first whole occurrence of the old name.
In a Rust head the restricted visibility `pub(in path)` precedes the identifier, so `pub(in crate::add) fn add` renamed to `put` becomes `pub(in crate::put) fn add`.
quarry then predicts the old glyph, and the Rename's canonical handle is wrong.
The case needs a module segment that spells the item's own name, so it is rare.

## Rejected

- code-correctness F3 (a `'`, one character and a `'` always reads as a character literal): the lens asks for no change, the change description names the choice under `To check by hand`, and no valid attribute hits the ambiguity.
- Stale alphabet list in `contracts/specs/loom-plan-spec.md:190-195`: it lists only `go`, `csharp` and `none`, and already left out `python` and `typescript` before this diff, so this change makes nothing there newly wrong.
- `TestRustAttributesEnd` as a per-helper test: the scanner is a pure lexer with corners the glyph chain cannot reach cheaply, which the testing rules cover as table rows; `TestTypeScriptDecoratorsEnd` sets the same precedent.
- A directory self glyph such as `crates/ring/src#` seeds no file, so a `--card` scope runs whole: this is coarser than narrowing but safe, consistent with TypeScript's none seeder, and the goal does not ask for directory narrowing.
