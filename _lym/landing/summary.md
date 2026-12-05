# Add a language table the gate, shell guard and landing read

Every choice that differs by language now reads a row of a new language table instead of a table or literal held in its own site.
The rows are `go`, `none`, `dotnet` and `python`, and each behaves as it did before.
Adding a language becomes one row in `internal/langtable/languages.yaml`, plus the glyph alphabet quarry ships for it;
code stays only behind the adapter kinds a row names.

## What changes

- `internal/langtable` (new) is the sole parser of `languages.yaml`, which is embedded in the binary.
  It imports the standard library and the YAML library alone.
  It refuses an unknown key, a duplicate row name, a kind its concern does not declare, a source extension two rows share,
  and an extension that is not lowercase letters and digits after its dot, because the shell guard joins extensions into a regular expression.
  A row key naming a test command, counter or result format is an unknown key: those stay `gate.tiers.<tier>` keys.
- A row holds files facts (source extensions, fixture directories, tool paths, the shell guard extensions, the build-config base names and extensions)
  and gate facts (scope kind, whether scope `own` and `--card` run as the diff scope, test unit noun, red-first kind, whether red-first runs the shared build,
  farm language, build cache kind, gate extras kind, and the narrowing source).
  `docs/languages.md` (new) describes the row, the kinds, how to add a language with shared kinds alone, and where a new kind's registry lives.
- `gate.scoper` keeps its key; its values are now the row names.
  `gateslot.LoadConfig` checks it against the shipped table, `gateslot.Config` carries the table (`Languages`),
  and its `Language()` method reads the hub's row.
  The scoper table and its row type in `internal/gateslot/scoper.go` are gone.
- Each concern has one registry keyed by the kind a row names, in the package that owns the concern:
  scope kind in `internal/gatecli/scopekind.go`, red-first kind in `internal/gatecli/redfirst.go`,
  gate extras kind (`goExtrasByKind`) in `internal/gateslot/language.go`, and build cache kind in `internal/buildcache`.
  A registry test fails when a kind its concern declares has no entry.
- The consumers that load a hub's config receive the table or row as a value; none reads a package-level table.
  A test hands the gate a parsed table with an extra row of `none` and `whole` kinds, and the gate treats it as the row says.
- Sites moved onto the table, with no change of behaviour for the four rows:
  - the shell guard builds `sourceFilePattern` from every row's shell guard extensions plus the language-neutral `md`, `yaml`, `toml`, `sh` and `ps1`;
  - the landing's fixer cap refuses the build-config base names and extensions of every row, beside `Makefile`, `gate.yaml` and `Directory.Build.*`;
  - `computeOverlap` in `internal/landingshed/mergerecord.go` and `owningPackageDir` in `internal/gatecli/budget.go`
    count packages by the source extensions of the rows whose scope kind is `go-packages`;
  - `gateslot.Config.NarrowingTrusted` reads the row's narrowing source, which only `go` sets (`.go`, `testdata`);
  - the Go gate extras in `internal/beamcli/dobbyprime.go` and the farm language in `internal/gatecli/farmroute.go` read the hub's row.
- Docs and patterns: `docs/overview.md` gains the `internal/langtable` module line, and `internal/heddleengine/glossary.md` gains **language row**.
  `PATTERN-language-table` is new; `PATTERN-leaf-packages` admits `internal/langtable` to `internal/shellguard`;
  `PATTERN-sole-parsers` and `PATTERN-code-conventions` name the table.

## Design decisions

- No hub override and no hub-defined language: a hub chooses its language by naming a row, and only a release changes a row.
- A row adds refusals to the shell guard and the fixer cap and never removes one a site holds fixed.
  `.fsproj` and `.vbproj` stay in the code of the dotnet scope kind and join neither list, so today's refused sets are unchanged.
- The shell guard loads no hub config, so it reads the embedded table through `langtable.Shipped()`, once, at package initialisation.
- `sourceFilePattern` and `redirectWritePattern` in `internal/shellguard/rows.go` change from constants to variables, as they are now computed from the table.
  The regenerated `settings-golden.json` differs only in the order of the extension alternation inside that pattern; the set of extensions is the same.
- The row holds a `farm_language` because the gate's farm routing (`farmLanguage` in `internal/gatecli/farmroute.go`, and its callers in
  `farm.go` and `farmchoice.go`) took its language from the old scoper table, which this change removes.
  That is the only farm fact moved; the rest of the farm is untouched, as are the plan, citation and `lym loom fmt` sites.
- lym's own Go tooling is untouched: `internal/commentlint/`, `internal/testcover/`, `internal/failuretrace/`,
  and the go.mod reads in the verify gates.

## To check by hand

- Run the gate, landing, shell guard, build cache and language table package tests before merging, for example `go test ./internal/langtable/... ./internal/gateslot/... ./internal/gatecli/... ./internal/landingshed/... ./internal/shellguard/... ./internal/buildcache/...`.
- The `settings-golden.json` diff should be the alternation order alone: confirm no extension was added or dropped.
- The `farm_language` of the `none` row is `go` and of `python` is empty, carried over from the old scoper table; confirm they match the farm's expectations.

## Merge danger

**Door:** two-way
**Blast radius:** gate
