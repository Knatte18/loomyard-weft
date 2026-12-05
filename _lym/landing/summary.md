# Language table: the farm's toolchain and dependency seams read the rows

The farm's language seams now read the rows of `internal/langtable` instead of hard-coded Go and .NET types.
A farm language is a row's `farm` block, plus one toolchain kind and one dependency kind when no existing kind fits.
Farm behaviour for `go`, `none`, `dotnet` and `python` is meant to stay as it was.

## What changes

- **Table.** A row holds a `farm` block of its own, a `farm_from` naming the row whose block it uses, or neither.
  The block holds the toolchain kind, program list, version pattern, program path inside a distribution,
  run settings with `{home}`, `{temp}`, `{root}` and `{toolchain}` placeholders, `go_flags`, `prebuilds`,
  `system_packages` and the dependency kind.
  `go` and `dotnet` own blocks, `none` has `farm_from: go`, and `python` has neither, so its tiers stay on this machine.
  The gate's `farm_language` key is gone: `Gate.FarmLanguage` is now derived from the block or reference.
- **Parser.** `langtable.Parse` refuses a row with both a block and a reference,
  and a `farm_from` naming a row that owns no block (a name further down the file is allowed).
  It also refuses a block with no program, an empty or non-compiling version pattern, a program path that is not a relative slash path,
  a run setting that is not `NAME=value`, and a placeholder outside the four it knows.
  `Table` gains `FarmLanguages` and `FarmOf`.
- **Kinds.**
  - Toolchain kinds `go-env` and `dotnet-sdk` each have a registry on the hub side (`hubToolchains` in `internal/farmlisten/language.go`)
    and on the server side (`serverToolchains` in `internal/farmserve/language.go`).
    The server side holds the cache directories and the settings derived at run time, such as .NET's symlink-resolved `DOTNET_ROOT`.
  - Dependency kinds `none`, `go-sum` and `nuget-lock` have `dependencyLayouts` in `internal/farmwire/dependency.go`,
    `hubDependencyKinds` and `serverDependencyKinds`.
    `go-sum` and `nuget-lock` carry the existing Go and NuGet code.
    A `none`-kind language names no dependencies and refuses a dependency stream by name.
- **Farm server.** It runs exactly the rows of its own embedded table that own a farm block (`servedLanguages`, from `langtable.Shipped()`).
  The wire gains no field.
  A `lymfarm` older than its `lym` refuses a language its table lacks, with the provisioning error that names the language.
- **Hub.** `gatecli` threads the table into the farm route, `DependencyProgram` and the farm tree.
  `farmPrograms` lists the programs of each farm block.
  A config built in code with no scoper no longer defaults to Go's farm language: its row is the one `farmLanguage` reads.
- **Docs.** `docs/languages.md` and `pattern/PATTERN-language-table.md` describe the farm group, the two farm kinds
  and that a farm language needs a toolchain kind unless an existing one fits.

## Design decisions

- The farm and the hub load the same embedded table from separate builds rather than shipping a row over the wire.
  A held farm takes no run of a hub until it runs the `lymfarm` installed beside that hub's `lym`, so the two tables match within one deploy.
- A farm block belongs to the row that names it, and a `farm_from` row shares the same block, as `none` shared Go's farm language before.
- `.fsproj` and `.vbproj` handling stays inside the `nuget-lock` kind's code.
- Out of scope, unchanged: the plan, citation and `lym loom fmt` sites, the tier0 literal scan,
  `pytest-counter`'s JUnit wire, and any Python farm feature.

## Tests

- A farm server test checks that the languages it runs are exactly the shipped table's rows that own a block.
- Each farm package that holds a kind registry has a test that fails when a declared kind has no entry.
- A farm route test hands it a parsed table with an extra row that has no farm language: the run stays local, with its reason.
- Parser tests cover the refusals above.
- Existing farm tests keep their expectations; only the constructors and lookups through which they reach the table changed.

## To check by hand

- A gate run on a live farm for `go` and for `dotnet`.
  Check the toolchain, the dependency cache and the run settings match what a run produced before this change.
- `docs/languages.md` says the red-first check does not read `red_first_shared_build`; this change leaves that as it was.

## Merge danger

**Door:** two-way
**Blast radius:** farm
