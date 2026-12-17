# Card 7 — farm-language-facts

**Create:**
- `lymnet/farmlang/farmlang.go`
- `plan:lymnet/farmlang#ToolchainKind` -> `type ToolchainKind string`
- `plan:lymnet/farmlang#DependencyKind` -> `type DependencyKind string`
- `plan:lymnet/farmlang#ToolchainKinds` -> `func ToolchainKinds() []ToolchainKind`
- `plan:lymnet/farmlang#DependencyKinds` -> `func DependencyKinds() []DependencyKind`
- `plan:lymnet/farmlang#Facts` -> `type Facts struct`
- `plan:lymnet/farmlang#Facts.Settings` -> `func (f Facts) Settings(home, temp, root, toolchain string) []string`
- `plan:lymnet/farmlang#Table` -> `type Table []Facts`
- `plan:lymnet/farmlang#Table.Of` -> `func (t Table) Of(language string) (Facts, bool)`
- `lymnet/testkit/netkit/languages.go`
- `plan:lymnet/testkit/netkit#FarmLanguageSets` -> `func FarmLanguageSets() map[string]farmlang.Table`
- `plan:lymnet/testkit/netkit#ShippedFarmLanguages` -> `func ShippedFarmLanguages() farmlang.Table`
- `plan:lymnet/testkit/netkit#NodeFarmLanguage` -> `func NodeFarmLanguage() farmlang.Table`
- `internal/gateslot/farmfacts.go`
- `plan:internal/gateslot#FarmFacts` -> `func FarmFacts(table langtable.Table) farmlang.Table`
- `cmd/lym/farmcontract_test.go`
- `plan:cmd/lym#TestFarmLanguageFacts_MatchTheShippedTable` -> `func TestFarmLanguageFacts_MatchTheShippedTable(t *testing.T)`

**Edit:**
- `lymnet/testkit/netkit/doc.go`
- `docs/overview.md`
- `docs/languages.md`

**Extends:**
- `internal/gateslot/doc.go`
- `cmd/lym#testOnlyCodeAllowed`
- `pattern/PATTERN-language-table.md`

**Uses:**
- `internal/langtable#Farm`
- `internal/langtable#Table.FarmLanguages`
- `internal/langtable#Table.FarmOf`
- `internal/langtable#ToolchainKinds`
- `internal/langtable#DependencyKinds`
- `internal/langtable/languages.yaml`

**Intent:** Declare the farm layer's language facts as plain data, the kind names its registries hold, and lym's one builder of them.

`lymnet/farmlang` is a farm-layer package.

- The kinds are named strings, spelled as the language table spells them:
  `go-env`, `dotnet-sdk`, `uv-python`, `node-dist` and `rustup`;
  `none`, `go-sum`, `nuget-lock`, `uv-lock`, `npm-lock` and `cargo-lock`.
  The constants take today's names, `ToolchainGoEnv` to `ToolchainRustup` and `DependenciesNone` to `DependenciesCargoLock`.
  `ToolchainKinds` and `DependencyKinds` return the whole lists.
- `Facts` is one language's farm block by value: `Name`, `Toolchain`, `Programs`, `VersionPattern` (`*regexp.Regexp`), `ProgramPath`, `RunSettings`, `GoFlags`,
  `Prebuilds`, `SystemPackages` and `Dependencies`.
- `Facts.Settings` fills the placeholders `{home}`, `{temp}`, `{root}` and `{toolchain}`, as `langtable.Farm.Settings` does.
- `Table` is the facts in table order, and `Table.Of` finds one by name.

`internal/gateslot` gets the builder, because both `cmd/lym` and `internal/gatecli` call it and `gatecli` cannot import a main package.
`FarmFacts` maps each language `table.FarmLanguages()` names to a `Facts`, each kind through its `String()`, so `langtable` stays the sole reader of the rows.

`netkit` gets the named fact sets the module's tests take:

- `ShippedFarmLanguages` holds the facts of every shipped farm language, written out as literals.
- `NodeFarmLanguage` holds the `typescript` row alone, for the tests of the node-dist kind.
- `FarmLanguageSets` returns both under the names `shipped` and `node`.

`farmcontract_test.go` is a tier0 file of `cmd/lym`, and its one test is the contract of those sets.
It adds about 0.1 seconds to a tier0 run.

- Each set of `netkit.FarmLanguageSets()` equals `gateslot.FarmFacts(langtable.Shipped())` cut to the languages the set names,
  compared field by field, with each version pattern compared by its text.
- The names of the `shipped` set equal `langtable.Shipped().FarmLanguages()`, in order.
- `farmlang.ToolchainKinds()` and `farmlang.DependencyKinds()` spell the same names as `langtable.ToolchainKinds()` and `langtable.DependencyKinds()`.

Only tests read the two kind lists, since the registries are maps keyed by the constants.
`testOnlyCodeAllowed` therefore admits `lymnet/farmlang.ToolchainKinds` and `lymnet/farmlang.DependencyKinds`,
as the oracle of the farm layer's registry tests and of this contract test.

A kind added to one side alone, or a fact changed in `languages.yaml`, so fails lym's tier0 gate.

`PATTERN-language-table.md` gains: the farm layer names its kinds in `lymnet/farmlang`, `gateslot.FarmFacts` is the one builder, and the contract test holds the two together.
`docs/languages.md`'s steps for adding a language gain the fact set in `netkit` and, for a new kind, the name in `farmlang`.

**ImpactSummary:** Additive in three packages; no production caller yet reads the facts.
