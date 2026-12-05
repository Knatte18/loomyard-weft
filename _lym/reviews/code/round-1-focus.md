---
round: 1
focus:
  - "internal/farmserve/golang.go, dotnet.go, language.go: do the data-driven Go and .NET toolchain paths reproduce today's behaviour (cache directories, DOTNET_ROOT symlink resolution, version pattern, program path, Go flags, prebuild, system packages) against the removed code?"
  - "internal/farmwire/dependency.go and the hub's reader and archive in internal/farmlisten: does each dependency kind (none, go-sum, nuget-lock) keep the held-file layout unchanged, including .fsproj and .vbproj under nuget-lock?"
  - "internal/langtable/langtable.go and languages.yaml: does the parser refuse a farm reference to a row without a block, and do the none row's reference to go's block and the farm-language set match the design?"
  - "internal/gatecli/farmroute.go: does a row with no farm language keep its run local with the existing reason, and does the route read the hub's row through gate.scoper rather than the embedded table?"
  - "internal/farmserve/serve.go and runner.go: does the server run exactly the embedded table's rows that own a farm block, with no wire field added and the existing provisioning error for an unknown language?"
  - "Acceptance criteria tests: is there a tier0 test for the server's languages matching the farm-owning rows, one per kind registry package (farmwire, farmlisten, farmserve) failing on a declared kind with no entry, and one for the extra-row local run? Check the existing farm tests keep their expectations unchanged apart from constructors and lookups."
  - "Test economy in the new langtable, farmwire, farmserve and gatecli tests: duplicate or tautological tests, and per-helper tests that a public-surface test already covers."
  - "docs/languages.md and pattern/PATTERN-language-table.md: does the diff land the farm group, the farm kinds and the toolchain-kind note, and do the docs and comments avoid naming the tooling?"
  - "Commit message trailers and the change description: any Loosened-Check or Pattern-Departure needs, and the Merge danger Door and Blast radius lines against the diff."
---

Seed focus from the decision record and the diff stat of the review range.
