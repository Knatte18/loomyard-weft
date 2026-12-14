---
round: 2
focus:
  - "internal/sourceformat/format.go, the `formatters` map, `underTestdata` and the `Format` doc comment, with docs/languages.md and internal/sourceformat/format_test.go: the decision record's `Added after Discussion (parent, 2026-12-14): Formatters leave testdata fixtures alone` asks that every formatter kind skip files under a testdata directory. Does each kind do so, do the comment and docs say so, and does a test on a tool-backed kind fail without the skip?"
  - "docs/research/harness-gap-survey.md preamble `outcome` and the study's `Outcome:` line in docs/research/README.md: the diff delivers Rust plan glyphs, which the study records as a gap. Do both entries report this as `PATTERN-research-preamble` asks, and do they agree with each other and with what the code does?"
  - "_lym/landing/summary.md: does the change description name every behaviour the diff changes, including any formatter or testdata change and the tests that pin it?"
  - "internal/planglyph/rust_attributes.go (`rustAttributesEnd`, `skipRustAttribute`, and the space-and-comment skipping they call) and `TestRustAttributesEnd` in internal/planglyph/handle_test.go: Rust block comments nest. Does the scan end at the declaration for nested comments inside and between attributes, and is TypeScript's non-nesting comment handling unchanged?"
  - "internal/planglyph/handle.go, `rustRenameDeclaration` and `renameHeadFrom`: in a head such as `pub(in crate::add) fn add(&self)` the old name also occurs in the visibility path. Which occurrence does a rename swap, and is the resulting canonical handle right?"
---

The entries cover the testdata skip, the research study's recorded outcome, the change description, and two lexical corners of the Rust declaration head.
