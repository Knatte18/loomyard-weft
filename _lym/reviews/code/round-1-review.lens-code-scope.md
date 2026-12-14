```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the decision that asks for it. The decision record is the only answer key.

**Decisions**
- G1 (Goal, Idea): scope a Rust tier run by the plan's glyphs, as Go's scoper does.
- G2 (Goal, Ready in quarry): lym takes quarry v0.8.0 as part of this work.
- A1 (Added after Discussion, parent, 2026-12-14): Formatters leave testdata fixtures alone. Every formatter kind in `internal/sourceformat/format.go` gets the `underTestdata` skip.

**Changes and the decision each traces to**
1. The quarry pin rises to v0.8.0 (`go.mod`, `go.sum`). Traces to G2.
2. The rust row in `internal/langtable/languages.yaml` gets `glyph_alphabet: rust` and `kind: none`, and the `TestShipped_PlanFactsResolveEachPlanLanguage` row changes with it. Traces to G1: the `none` seeder seeds the glyph's file for `rustimpact.DeriveCards`.
3. `alphabetCodes` in `internal/planglyph/alphabet.go` gains a `glyph.Rust` entry, plus `rustResignWay` and the doc edits to `dottedOwner` and `noUnitHold`. Forced by change 2: `alphabetCodes` panics on an alphabet with no entry.
4. The Rust rename heads: `rustRenameDeclaration`, the `nameSuffix` parameter on `renameHeadFrom`, the new `rust_attributes.go`, and the rename of `skipTypeScriptTrivia` to `skipSpaceAndComments` in `typescript_decorators.go`. Forced by change 3, since an alphabet entry needs a `renameDeclaration`. Sharing the skipper is the smallest change that lets `rust_attributes.go` reuse it, not separate scope.
5. The tests: `glyphchain_rust_test.go` with its testdata fixture `rustchain/src/shop/*.rs`, `TestRustAttributesEnd`, the Rust row in `TestCardSeeds`, `glyph.Rust` added to the alphabet scan's map, and the opt-out row of `TestPlanGlyphLanguage` changed from `rust` to `cobol`. Forced by changes 2 to 4. `TestPlanGlyphLanguage` had to change because `rust` now names an alphabet.
6. The docs: `docs/rust-hub.md`, `docs/languages.md` and `internal/planparser/doc.go`. Forced by change 2, because each described Rust as having no glyph alphabet or left it out of the alphabet list.

**Changes each decision has**
- G1: changes 2 to 6.
- G2: change 1.
- A1: none.

No change lacks a decision, so there is no unrequested scope.

**Findings**

1. BLOCKING, class `scope`, at `internal/sourceformat/format.go:55`. The parent's Added after Discussion entry "Formatters leave testdata fixtures alone" was never carried out.
   - Neither commit in the range touches `internal/sourceformat` (`git diff --stat 391b9a3e..HEAD` lists 18 files and none is under it).
   - At HEAD, `format.go:51` gives only `FormatterGoFormat` the `skip: underTestdata` entry. `format.go:55` still has `FormatterRustfmt: {tool: rustfmtTool, runs: rustfmtEditionRuns}` with no skip, and so do Ruff, NodePackage and DotnetWhitespace (`format.go:52-54`).
   - So the format step still runs rustfmt on the new fixtures under `internal/planglyph/testdata/rustchain`. That is the Darn-Write gate failure this decision was recorded to fix.
   - The doc comment at `format.go:104` ("So is a Go file under a `testdata` directory") and the tests in `internal/sourceformat` need the same change.
   - Evidence: the record's Decisions section, the diff stat, and `format.go:49-68`.

2. LOW, class `consistency`, in `_lym/landing/summary.md`. The change description does not mention the A1 decision. Its "What changes" list has nothing on formatters or testdata, so nothing in it admits the gap or excuses it. This finding goes away once finding 1 is fixed and the description is updated.

Tool calls: 1. `git diff --stat` over the review range, to confirm the full list of changed files. The diff pieces in my context are split by package, so they could not show that `internal/sourceformat` is absent.

No throwaway repositories created.
