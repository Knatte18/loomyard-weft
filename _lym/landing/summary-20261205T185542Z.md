# Farm toolchain and dependency seams read the language table's blocks

A farm language is now a row of the language table that owns a `farm` block.
Adding one is that block, plus a toolchain kind and a dependency kind when no existing kind fits;
the farm behaviour of the `go`, `none`, `dotnet` and `python` rows stays as it was.

## The table

- A row may own a `farm` block, or name with `farm_from` the row whose block its runs use, or have neither.
  `none` names `go`'s block, so its farm language stays Go; `python` has neither and stays local.
- The block holds the toolchain kind (`go-env`, `dotnet-sdk`), the program list, the version pattern,
  the program's path inside a distribution, the run settings with `{home}`, `{temp}`, `{root}` and `{toolchain}` placeholders,
  the added Go flags, the prebuild switch, the system packages and the dependency kind (`none`, `go-sum`, `nuget-lock`).
- `Gate.FarmLanguage` is now resolved by the parser from the block or the reference, and the `gate.farm_language` key is gone.
- The parser refuses a reference to a row that owns no block, a row with both, an undeclared kind,
  a block with no program, a version pattern that does not compile, a program path outside the distribution,
  and a run setting that is not `NAME=value` or holds an unknown placeholder.
- `Table.FarmLanguages` and `Table.FarmOf` give the rows that own a block, and a named row's block.

## The farm packages

- `internal/farmwire`: `Language.HeldFiles`, `IsDependencyFile` and `IsHeldMarker` become methods of a `DependencyLayout`,
  looked up by dependency kind with `LayoutOf`.
  `Languages()`, `Program()` and `LanguageDotnet` are gone.
  `LanguageGo` stays: the Hello's Go-only version list and a gate config built with no scoper name it.
- `internal/farmlisten`: `hubToolchains` holds the hub's probe, distribution filter and dependency program per toolchain kind;
  `hubDependencyKinds` holds the worktree reader and archive per dependency kind.
  `WorktreeDependencies`, `CallerToolchain` and `DependencyProgram` take the hub's table,
  and `DependencySource` and the listener's `Options` carry it.
  The `.fsproj` and `.vbproj` project suffixes stay in the `nuget-lock` kind's code.
- `internal/farmserve`: `serverToolchains` holds each toolchain kind's caches, derived settings and cache walk,
  such as .NET's symlink-resolved `DOTNET_ROOT`, with cache directories named by `lymdirs` constants;
  `serverDependencyKinds` holds each dependency kind's cache, settings and cache walk.
  Everything else a language had in code (version form, program path, the fixed run settings,
  `-mod=readonly`, prebuild and the .NET system packages) now comes from the block.
- `internal/gatecli`: the farm route, the listener start and the dependency sends read the hub's table through `gate.scoper`.
  `farmPrograms` lists every program of each block, which is one per shipped row.

## Design decisions

- The farm server runs exactly the rows of the table built into its own binary that own a block, built once from the one shipped load.
  It loads no hub config and the wire gains no field: a held farm runs the `lymfarm` installed beside its hub's `lym`,
  so both read the same table, and an older `lymfarm` refuses a language its table lacks with the existing provisioning error.
- A gate config built in code with no scoper already took Go as its farm language; it now reads the shipped table for Go's block.
- A run's environment holds the same entries as before.
  Their order changes: the entries a kind derives (`GOCACHE`, `GOMODCACHE`, `GOPROXY`, `DOTNET_ROOT`, `NUGET_PACKAGES`)
  now come before the block's fixed ones.
- A farm kind's code spans both ends of a run, so each farm package that holds code for a kind has its own registry for it.
  `PATTERN-language-table` and `docs/languages.md` list them.

## Tests

- `TestServedLanguages_AreTheShippedRowsThatOwnAFarmBlock` in `internal/farmserve` pins the served languages to the shipped rows that own a block.
- `TestKindRegistries_CoverEveryDeclaredKind` in `internal/farmserve` and `internal/farmlisten`,
  and `TestLayoutOf_CoversEveryDependencyKind` in `internal/farmwire`, fail while a declared kind has no entry.
- `TestFarmBar_ARowWithNoFarmLanguageStaysLocal` hands the farm route a parsed table whose row has no farm language.
- `TestParse_RefusesAMalformedTable` gains the farm refusals, and `TestParse_AFarmReferenceTakesTheOwnersBlock` pins a forward reference and the placeholder filling.
- The existing farm tests keep their expectations; only the constructors and lookups through which they reach a language changed.

## Merge danger

**Door:** two-way
**Blast radius:** farm
