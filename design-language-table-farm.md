# Language table, part 2: the farm's toolchain and dependency seams read the rows

`language-table-farm` · Task · enhancement, farm, docs · starting · Worktree-Create

Depends on: [`language-table-gate`](design-language-table-gate.md)

Part 2 of 3 of the language table, split from the Sketch `language-as-config` on the operator's word (2026-12-05).
It builds on part 1, which made `internal/langtable` and moved the gate onto it.

## Goal

The farm's language seams read the language table's rows, so a farm language is a row's farm block plus,
when no existing kind fits, one toolchain kind and one dependency kind.
lym's farm behaviour for `go`, `none`, `dotnet` and `python` stays what it is today.

## Operator decision (2026-12-05)

Adding a language is about one config entry, plus the glyph alphabet quarry supplies for it.
The design below was approved as the Sketch `language-as-config` and split into three darn tasks on the operator's word.

## Design

### The farm group of a row (D2)

A row has either a farm block of its own, or the name of the row whose farm block its runs use, or nothing for a language no farm runs.
A farm block holds its toolchain kind, its program list, its toolchain version pattern, its program's path inside a distribution,
its run settings with placeholders for the run's home, temp, RAM root and toolchain, its added flags, whether it prebuilds,
its system packages, and its dependency kind.
The farm languages are the rows that own a farm block; the `none` row names `go`'s block, as its farm language is Go today.
`gate.farm.toolchains` names farm languages, as it does today.
The table's parser refuses a farm reference to a row that owns no farm block.

### Kinds and registries (D3)

- toolchain kind (`go-env`, `dotnet-sdk`) on both farm sides: the hub's probe and distribution filter,
  and the server's settings derived at run time, such as .NET's symlink-resolved `DOTNET_ROOT`;
  the kind's server registry entry names its cache directories by `lymdirs` constants, as `internal/farmserve`'s Go and .NET languages do today;
- dependency kind (`none`, `go-sum`, `nuget-lock`): the held-file layout in `internal/farmwire/dependency.go`,
  the hub's reader and archive, and the server's cache walker; `.fsproj` and `.vbproj` stay in the `nuget-lock` kind's code.

A row with a farm block always names a toolchain kind.
The sites are `internal/farmwire/dependency.go`, `internal/farmlisten/language.go` and `internal/farmserve/language.go`,
and the farm route reads the hub's row through `gate.scoper`.
The farm server loads no hub config and reads the embedded table through the one load of it in `internal/langtable`.

### The farm server reads the same table from its own build (D7)

The farm server runs exactly the rows of its own embedded table that own a farm block, and the wire gains no field for a row.
A held farm takes no run of a hub until it runs the `lymfarm` build installed beside that hub's `lym` (`internal/farmlisten/update.go`),
so the two tables match while `lym` and `lymfarm` come from one deploy.
A `lymfarm` older than its `lym` refuses a language its table lacks with today's provisioning error naming the language.
A row with no farm language keeps its tiers on this machine through the farm route's existing reason for a language no farm runs.

### No change of behaviour (D5)

For `go`, `none`, `dotnet` and `python`, every farm result stays what it is today.
`docs/languages.md` gains the farm group, the farm kinds, and that a farm language needs a toolchain kind unless an existing one fits.

## Out of scope

- The plan, citation and `lym loom fmt` sites and the tier0 literal scan (part 3).
- `pytest-counter`'s JUnit wire, counter and results lines, which are tier-keyed and language-neutral and stay as they are.
- Any Python farm feature: `python-farm-toolchain` and `python-farm-deps` build python's block and kinds on this.
- Any board entry.

## Acceptance criteria

- A tier0 test in the farm server that the languages it runs are exactly the shipped table's rows that own a farm block.
- In each farm package that holds a kind registry, a tier0 test fails when a kind its concern declares has no entry there.
- A tier0 test hands the farm route a parsed table with an extra row with no farm language, and the run stays local with its reason.
- The table parser refuses a farm reference to a row without a block.
- The existing farm tests pass with their expectations unchanged, bar the constructors and lookups they reach the table through.
