---
round: 1
focus:
  - "internal/shellguard/rows.go and internal/landingshed/fixcap.go: do the table-fed sets equal today's sets, with `.fsproj` and `.vbproj` in neither list, the go build-config names exactly `go.mod`, `go.sum`, `go.work`, and the language-neutral entries still fixed in the site?"
  - "internal/langtable/langtable.go and languages.yaml: does the parser refuse each case the record lists (unknown key, duplicate row, undeclared kind, shared source extension, malformed extension), is any test command, counter or result format key an unknown key, and does the package import only the standard library and the YAML library?"
  - "Kind registries in internal/gatecli (scopekind.go, redfirst.go), internal/buildcache and the gate extras: does each registry have a coverage test failing on a declared kind with no entry, and does any decision site read a package-level table instead of receiving the table or row as a value?"
  - "internal/gateslot/language.go, config.go and the removed scoper.go: for go, none, dotnet and python, do scope, own and card as diff, test unit, red-first, shared build, build cache, Go extras and narrowing source match the old scoper rows, and is NarrowingTrusted false for none, dotnet and python?"
  - "internal/landingshed/mergerecord.go and internal/gatecli/budget.go: does package-directory counting use the source extensions of the rows whose scope kind is go-packages, with behaviour unchanged?"
  - "Card tiers' Go build-tag reads (internal/gatecli/cardtiers.go), the Go module reads in gomodule.go, and the card vet run's go-packages condition restored in aa2b54ae1: does behaviour stay as before for every row?"
  - "Docs and pattern entries: do docs/languages.md, the docs/overview.md module line, the glossary line and the PATTERN-language-table, PATTERN-leaf-packages, PATTERN-sole-parsers and PATTERN-code-conventions changes land with the declared text, and does any new prose name the tooling that wrote it?"
  - "Changed existing tests, including internal/claudeengine/testdata/settings-golden.json: is each change limited to constructors, lookups and the import allowlist, or the extension-alternative order the commit message names, with no assertion widened or removed?"
  - "Test economy in the new tests (langtable_test.go, scopekind_test.go, config_test.go, buildcache tests): any duplicate, tautological or per-helper test, naming the covering test?"
---

Seed focus from the decision record's design (D1 to D5, D10) and acceptance criteria, checked against the diff stat and commit messages.
