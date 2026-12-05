# Read the gate's language choices from one shipped language table

Adding a language to lym should be one row of data, not a new branch in each caller.
This change adds that table and moves the gate, the build cache trim, the shell guard and the landing onto it.
Go, C#/.NET, Python and `none` are now rows of the table, and lym behaves for each of them as it did before.

## What changes

- **`internal/langtable` (new).**
  It parses `languages.yaml`, a YAML file embedded in the binary, into one row per language.
  A row holds files facts (source extensions, fixture directories, tool paths, shell guard extensions, build configuration files)
  and gate facts (own and card as diff, test unit, red-first shared build, narrowing source).
  It also names one adapter kind for each concern: scope, red-first, gate extras and build cache.
  The package declares each concern's closed set of kinds.
  `Parse` refuses an unknown key, a duplicate row name, an undeclared or missing kind, a source extension two rows share,
  and any extension that is not a dot followed by lowercase letters and digits.
  A row key naming a test command, counter or result format is an unknown key: those stay `gate.tiers.<tier>` keys.
  `Shipped` parses the embedded file once.
- **The scoper table in `internal/gateslot/scoper.go` is removed.**
  `gateslot.Config` now carries the language table it checked `gate.scoper` against, in `Languages`.
  `Language()` returns the hub's row, and `RedFirstMode`, `GoExtras` and `NarrowingTrusted` read that row.
  `gate.scoper` keeps its key, its category and its values, so no config is reinterpreted or moved.
- **One registry per concern, keyed by kind:**
  - `scopeKinds` in `internal/gatecli/scopekind.go`.
    Each entry holds the kind's scope derivation, whether `--tier0-base` and `diff_only` narrow from the Go import graph,
    how the `--guards` refusal reads, and the closing lines (dotnet's unrun-project lines).
    `computeScope` now hands the call to the kind's `derive`, and the Go derivation moved unchanged into `goPackagesScope`.
  - `redFirstKinds` in `internal/gatecli/redfirst.go`.
    The overlay and checkout runs split into `runGoOverlayRedFirst` and `runDotnetCheckoutRedFirst`.
    The `none` kind exits unjudged, as before.
  - `goExtrasByKind` in `internal/gateslot/language.go`.
  - `trims` in `internal/buildcache/buildcache.go`.
    `buildcache.Trim` now takes the row instead of the scoper name.
- **Sites that read every row, in every hub:**
  - The shell guard's refused extensions are the rows' shell guard extensions plus the fixed language-neutral ones.
  - The landing's fixer cap refuses the rows' build configuration files plus `Makefile` and `gate.yaml`.
  - The merge record's package overlap and the package time budget count package directories
    by the source extensions of the rows whose scope kind is `go-packages`.
  `.fsproj` and `.vbproj` stay out of both lists, so neither refusal set changes.
- **Docs.**
  `docs/languages.md` (new) describes the row schema, lists the kinds and their registries, and explains how to add a language or a kind.
  `docs/overview.md` gains the module line, the glossary gains **language row**,
  and the PATTERN overview gains `PATTERN-language-table`.
  The leaf-package, sole-parser and code-convention backgrounds now name the table.

## Design decisions

- Kinds are integer enums whose zero values are `whole`, `none`, `none` and `none`.
  A gate config built in code that names no row therefore gets the zero row, which narrows nothing, as the old zero scoper row did.
  The parser still requires every row to name each kind, so the file never leans on a default.
- No decision site reads a package-level table.
  A site that loads the hub's gate config reads the row through that config.
  The shell guard and the landing call sites pass `langtable.Shipped()` into functions that take the table as a value,
  so a test can hand any site a table it parsed itself.
- The farm's language per row stays a small map in `internal/gatecli/farmroute.go`, keyed by row name.
  Moving the farm's toolchain and dependency choices onto the table is a separate change, and that change replaces this map.
- Under the `whole` scope kind, a `--card` call still reads the plan and refuses an unknown card id or a missing plan, as before.
  It no longer computes the cards' Go packages, which that kind never used.
- The shell guard now builds its source-file pattern from the rows, so the order of its alternatives changed
  from `go|mod|sum|md|ya?ml|toml|sh|ps1|cs|csproj|sln|props|targets|py`
  to `go|mod|sum|cs|csproj|sln|props|targets|py|md|ya?ml|toml|sh|ps1`.
  The set is the same.
  `internal/shuttleengine/claudeengine/testdata/settings-golden.json` was re-rendered with its `-update` flag,
  and differs from the old golden only in that order.
- No code reads the `fixture_dirs`, `tool_paths` and `red_first_shared_build` facts yet;
  the shared build flag was likewise unread in the old scoper table.
  The table holds them so the sites that need them read a row instead of a literal.

## Tests

- `internal/langtable`:
  - the shipped rows' gate facts equal the old scoper table's values for `go`, `none`, `dotnet` and `python`;
  - the files facts the every-row sites read;
  - each parser refusal;
  - a leaf import check.
- `internal/gatecli`: the scope and red-first registries cover every declared kind.
  A parsed table with an extra `whole`/`none` row runs its computed scope whole, leaves red-first unjudged and takes no Go extras.
- `internal/gateslot` and `internal/buildcache`: their registries cover every declared kind.
- The existing gate, landing, build cache and shell guard tests keep their expectations.
  Only the constructors and lookups they reach the table through change, and `internal/shellguard/rows_test.go` admits `internal/langtable`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
