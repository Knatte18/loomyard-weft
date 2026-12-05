```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the amended board entry (code-scope lens).

**Decisions.** The answer key is the decision record alone. Its goal points are D2, D3, D7, D5 and the acceptance criteria. The record has no `Added after Discussion` entries.

- **D2, the farm group of a row.** Built by:
  - C1: in `internal/langtable/langtable.go`, the `Farm` block, `farm_from`, the parse of the block, the forward-reference resolution, `FarmLanguages`, `FarmOf` and `Settings`.
  - C2: in `languages.yaml`, the go and dotnet blocks, `none: farm_from: go`, and python left with neither.
  - C3: the parser refuses a reference to a row without a block (`langtable.go` lines 240-252 of the diff).
  - The other block checks (both block and reference, no program, bad pattern, bad path, bad setting, unknown placeholder) are part of parsing the block D2 introduces. They are not added scope.
  - `gate.farm.toolchains` is unchanged, and still validated only for duplicates (`internal/gateslot/config.go:492`). It "names farm languages, as it does today".
- **D3, kinds and registries.** Built by:
  - C4: the toolchain and dependency kind declarations in langtable. `kindNamed` refuses an empty name (`langtable.go:570-575`), so a block always names a toolchain kind.
  - C5: in `internal/farmwire/dependency.go`, `DependencyLayout`, `dependencyLayouts` and `LayoutOf`, and the removal of `Languages`, `Program` and `LanguageDotnet`.
  - C6: in `internal/farmlisten/language.go`, `hubToolchains` and `hubDependencyKinds`. `.fsproj` and `.vbproj` stay in `projectFileSuffixes`, which only the `nuget-lock` kind's `worktreePackages` reads.
  - C7: in `internal/farmserve`, `serverToolchains` and `serverDependencyKinds`, with cache directories named by `lymdirs` constants (`golang.go`, `dotnet.go`). `DOTNET_ROOT` is derived by `dotnetSDKToolchain.settings`.
  - C8: the gatecli route, listener and dependency sends read the hub's table through `farmTable(cfg)`, which is `cfg.Languages` loaded via `gate.scoper`.
- **D7, the server reads its own table.** Built by:
  - C9: `servedLanguages` over `langtable.Shipped()`, with no wire field added. `findToolchain` keeps the provisioning refusal for an unknown language.
  - C10: the `farmBar` reason is unchanged, with a new test for the extra row.
- **D5, no change of behaviour, plus docs.** Built by:
  - C2's block values, which carry the removed per-language constants.
  - C11: `docs/languages.md`, which gains the farm group, the farm kinds and the "needs a toolchain kind unless an existing one fits" line.
- **Acceptance criteria.** Each is built by a test:
  - `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock`.
  - The `TestKindRegistries_CoverEveryDeclaredKind` tests in farmlisten and farmserve, and `TestLayoutOf_CoversEveryDependencyKind` in farmwire.
  - `TestFarmBar_ARowWithNoFarmLanguageStaysLocal`.
  - The parser refusal rows.
  - The existing tests, with only their constructors and lookups changed.

**Changes forced by a traced change.**

- Removing the `gate.farm_language` table key: D2 derives the farm language from the block or the reference, so the key is gone (`languages.yaml`, `gateFile`, docs).
- The `farmTable` fallback to `Shipped()` when there is no scoper (`farmroute.go:151`): this mirrors the existing Go fallback in `farmLanguage`.
- `PATTERN-language-table.md`: its registry list and the farm-server bullet become stale after D3 and D7.
- `farmkit` gaining `Languages`; the doc.go edits in farmwire, farmserve and langtable; the test edits from `LanguageDotnet` to `Language("dotnet")`.
- `TestShipped_FarmBlocksOfEachFarmLanguage` and `TestParse_AFarmReferenceTakesTheOwnersBlock`, which pin the new block data and the reference.
- Commit 6d8023939, which fixes this range's own test YAML.

**Changes that trace to no decision:** none.

**Decisions that no change builds:** none.

**Findings:** none.

Tool calls:
1. A grep of `internal/gateslot/config.go` for the `gate.farm.toolchains` validation, the diff stat, and `kindNamed` in langtable. My context lacked whether the toolchains validation depended on the removed `farmwire.Languages`, and whether an empty toolchain kind is refused.

I created no throwaway repositories.
