---
round: 1
focus:
  - "internal/planparser (join.go, glyphref.go, parse.go, validate.go, plan.go): does every reader compare the resolved row, never the raw front matter string, so joined `csharp` and `dotnet` parts count as one language and an absent language reads as `go`?"
  - "internal/langtable/langtable.go: does the parser refuse a glyph alphabet name equal to another row's name or shared by two rows, and does python resolve with glyph checks off?"
  - "internal/planglyph/languagemismatch.go and resign.go, internal/batcher/boundary.go: is the plan kind read through the row for every D3/D5 site, with no language literal left and the same behaviour for go, none and csharp?"
  - "internal/loomcli/fmtverb.go and landingdeps.go (fixerTestFileMatcher): does `lym loom fmt` refuse a formatter kind `none` row and an unheld extension with the named message, and does the fixer cap read the plan's row patterns, the union without a plan, and every path as a test file for a row without patterns?"
  - "internal/loomshed (citations.go, docgo.go, gates.go, seamtest.go): do glyph-unit acceptance and the Go package walk keep today's behaviour for a dotnet hub, and does docgo read the go-packages rows' source extensions?"
  - "internal/langtable/literalscan_enforcement_test.go: does the scan match whole literals only, cover non-test files under internal/ and cmd/, and hold exactly the exempt set D6 lists; do the registry-completeness tests exist in each package with a kind registry, and the quarry glyph-name test?"
  - "Test changes at the base (testfile_test.go removed, validate_test.go, fixcap_test.go, finalize_queue_integration_test.go, cmd/lym/filelength_test.go): is any existing expectation widened or dropped beyond constructor and lookup changes, and does the diff add tests that duplicate existing coverage?"
  - "Plan texts and docs (loom-plan-spec, loom-plan-csharp-spec, loom-plan-checks-spec, loom-block-plan-overview stencil, docs/languages.md, the unrecognized-language message, PATTERN.md and pattern/PATTERN-language-table.md): do they name a plan's language as a row's name or its glyph alphabet's name, and does any text name the tooling that wrote the change?"
---

Focus covers the decision record's D1 to D6, its plan texts and its acceptance criteria.
