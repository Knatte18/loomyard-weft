```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads or asserts it, and checked whether the diff leaves any of those wrong.

## Per change: the set found, covered or not

- **The `glyph_alphabet: rust` and `kind: none` lines in the `rust` row** (`internal/langtable/languages.yaml:336-339`):
  - `langtable_test.go` `TestShipped_PlanFactsResolveEachPlanLanguage`: covered.
  - `planparser/glyphref_test.go` `TestPlanGlyphLanguage`: covered by moving its opt-out row to `cobol`.
  - `planparser/parse.go:166`: canonicalization now runs on Rust plans. Covered by `TestGlyphChain_Rust`.
  - `validate.go:187` (`plan-language-mismatch`): now counts `.rs` files. This is intended and nothing contradicts it.
  - `planglyph/languagemismatch.go:34`: same as `validate.go`.
  - `edittestfile.go`: now checks Rust plans but only matches `_test.go`, so a Rust plan never hits it. Harmless.
  - `loomshed/citations.go:201` `isMemberGlyph`: now accepts a `.rs` unit as a member glyph. Consistent.
  - `gateslot/tiers.go:760` `TiersValue`: prints the alphabet name `rust`, the same spelling as the scoper. Covered.
  - `CardSeeds` (`planparser/seed.go`) → `rustimpact.DeriveCards`: covered by the new `TestCardSeeds` row.
  - Docs `docs/languages.md`, `docs/rust-hub.md` and `planparser/doc.go`: updated.
  - `contracts/specs/loom-plan-spec.md:190-195`: lists only `go`, `csharp` and `none`; it already left out `python` and `typescript` before this diff, so the change does not force an edit there.
  - The `internal/lenses/sets/rust.yaml` lens set: says nothing about glyphs. Covered.
- **The new `alphabetCodes[glyph.Rust]` entry**: the registry coverage test over the shipped table and the alphabet scan (`scannedAlphabets` gains `Rust`) both cover it. Its doc comments `dottedOwner` and `noUnitHold` are updated. Covered.
- **`renameHeadFrom` gains a `nameSuffix` parameter**: every caller in `handle.go` (`headRenameDeclaration`, `typeScriptRenameDeclaration`, `rustRenameDeclaration`) is updated. Covered.
- **`skipTypeScriptTrivia` renamed to `skipSpaceAndComments`**: no reference to the old name is left under `internal/`, `docs/` or `pattern/`. Covered.
- **New fixtures under `internal/planglyph/testdata/rustchain/`**: the source format step's `rustfmt` formatter reaches them. **Not covered** (finding 1).
- **Rust plans can now use glyphs, the gap a study under `docs/research/` records**: the study's preamble and index entry are not updated. **Not covered** (finding 2).
- **Commit messages**: neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The directive declares no PATTERN changes, so there is nothing to check for landing.

## Findings

1. **BLOCKING**, class `design`, at `internal/sourceformat/format.go:51-55`. The diff adds `.rs` fixtures under `testdata`, but only the Go formatter kind (`FormatterGoFormat`) skips paths under `testdata`. `FormatterRustfmt` has no `skip: underTestdata`, so the format step still runs `rustfmt` on `internal/planglyph/testdata/rustchain/src/shop/*.rs`. That is the failure the decision record's added entry "Formatters leave testdata fixtures alone" asks to remove, and the entry asks for the skip on every formatter kind.
   - Two other places still describe the skip as Go-only and would need to change with it: `docs/languages.md:78` ("That step leaves a Go file under a `testdata` directory as it is.") and the `Format` doc comment at `format.go:104`.
   - `format_test.go:53-55` pins the skip only for `sub/testdata/a.go`.
   - Evidence: `format.go:49-55`, `format.go:104` and `format.go:117`, read at HEAD. `git log -- internal/sourceformat/format.go` shows no commit in the review range.
2. **BLOCKING**, class `consistency`, at `docs/research/harness-gap-survey.md:3-14` and its entry in `docs/research/README.md:536`. Two passages of the study record that Rust plan glyph checks are missing:
   - Line 218: "What none of the three gets without outside work: plan glyphs, since `quarry` v0.7.0 carries tree-sitter grammars for C#, Go, Python and TypeScript only".
   - Line 274: "For all three, plan glyph checks wait on a `quarry` release with the language's tree-sitter grammar."

   This diff delivers that for Rust, which makes it a change that acts on the study. `PATTERN-research-preamble` requires such a change to update the report's `outcome` and its index entry in the same change; the diff leaves both as they were.
   - Whether this counts as "acting on" the study is a judgment call. The study's earlier Rust-row change did update the outcome.
   - Evidence: `harness-gap-survey.md:8-13`, `:218`, `:274`, and `pattern/PATTERN-research-preamble.md` under Rule.

## Tool calls

1. A grep for leftover `skipTypeScriptTrivia` references, Rust-related stencils and lens sets, stale "no glyph" wording, and the `testdata` and `rustfmt` lines in the docs, plus the `Format` doc comment in `format.go`. My context lacked a repo-wide search for these members of the affected set.
2. A grep for glyph wording in `internal/lenses/sets/rust.yaml`, Rust mentions in the stencils, and the `testdata` cases in `sourceformat/format_test.go`. My context lacked the lens set's contents and the format tests.

I created no throwaway repository.
