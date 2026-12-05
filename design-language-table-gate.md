# Language table, part 1: the table, and the gate, build cache, shell guard and landing reading it

`language-table-gate` · Task · enhancement, gate, config, landing, process, pattern, heddle, docs · draft

Depends on: [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md), [`pytest-counter`](design-pytest-counter.md), [`gate-test-refuses-without-tier0`](design-gate-test-refuses-without-tier0.md), [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md)

Part 1 of 3 of the language table, split from the Sketch `language-as-config` on the operator's word (2026-12-05).
Parts 2 (farm) and 3 (plan) build on this one.

## Goal

Adding a language to lym is one row in lym's language table, plus the glyph alphabet quarry ships for it.
Every language-aware part of lym that serves a hub repository reads that row,
and Go, C#/.NET, Python and `none` become rows of the table with lym behaving for them exactly as it does today.
Code stays only for what a row cannot say as data, behind adapter kinds the row names.
This part builds the table and moves the gate, build cache, shell guard and landing sites onto it.

## Operator decision (2026-12-05)

Adding a language is about one config entry, plus the glyph alphabet quarry supplies for it.
The design below was approved as the Sketch `language-as-config` and split into three darn tasks on the operator's word.

## Design

### The table (D1)

- lym's languages live in one table in `internal/langtable` (new), read from one YAML data file embedded in the binary.
- `internal/langtable` is the file's sole parser and imports the standard library and the YAML library alone.
- It refuses an unknown key, a duplicate row name, a kind its concern does not declare,
  a source extension two rows share, and an extension that is not lowercase letters and digits after its dot,
  since the shell guard joins it into a regular expression.
- No hub override and no hub-defined language: a hub chooses its language by naming a row.
- `gate.scoper` keeps its key and its Guard class, and its values are the table's row names,
  so `go`, `none`, `dotnet` and `python` keep their meaning and no reinterpretation or move table is needed.
- A row's facts feed the shell guard's refused extensions, the fixer cap's build-config refusal and the narrowed-gate trust;
  a row adds refusals to the first two and never removes one a site holds fixed; only a lym release changes a row.

### What a row holds in this part (D2)

The exact schema is the implementer's; parts 2 and 3 add the farm and plan groups.

- **Files**: its source extensions, its fixture directories, the paths its tools leave that no test reads (a venv, a cache),
  and two build-config lists, each with its one reader:
  - the extensions the shell guard refuses a shell write to:
    go row `.go`, `.mod`, `.sum`; dotnet row `.cs`, `.csproj`, `.sln`, `.props`, `.targets`; python row `.py`;
  - the build-config base names and extensions the landing's fixer cap refuses:
    go row `go.mod`, `go.sum`, `go.work`; dotnet row `.csproj`, `.sln`, `.props`, `.targets`.

  `.fsproj` and `.vbproj` stay in the code of the dotnet scope kind and join neither list,
  so `sourceFilePattern` in `internal/shellguard/rows.go` and the refusals of `internal/landingshed/fixcap.go` keep today's sets.
- **Gate**: its scope kind, whether scope `own` and `--card` run as the diff scope, its test unit noun,
  its red-first kind and whether red-first runs the shared build first, its build cache kind, its gate extras kind,
  and its narrowing source: the one source extension and fixture directory over which a gate narrowed to its scope is trusted,
  absent for a row whose narrowed gate is never trusted.

### Kinds and registries (D3)

`internal/langtable` declares each concern's closed set of kind names, and a row names one kind per concern;
each concern has one registry, keyed by kind, in the package that owns the concern:

- scope kind (`whole`, `go-packages`, `dotnet-projects`, `python-test-files`) in the gate's scope derivation,
  which also holds the dotnet-only text in `internal/gatecli/`;
  `go-packages` also covers the card tiers' Go build-tag reads (`internal/gatecli/cardtiers.go`);
  its implementations stay in `internal/impactset`, `internal/dotnetimpact` and `internal/pythonimpact`;
- red-first kind (`none`, `go-overlay`, `dotnet-checkout`) in the gate's red-first;
  `go-overlay` also covers the Go module reads of `internal/gatecli/gomodule.go`;
- gate extras kind (`none`, `go`) in the gate: the guard step, `//lym:only` markers, green carry-over and the tmux prebuild,
  with the Go extras in `internal/beamcli/dobbyprime.go`;
- build cache kind (`none`, `go`) in `internal/buildcache/buildcache.go`.

Each consumer that loads a hub's config receives the table or its row as a value from the call that loads that config,
and no such decision site reads a package-level table, so a test hands a consumer a table it parsed itself.
The shell guard loads no hub config: it reads the embedded table through the one load of it in `internal/langtable`,
through a new admission of `internal/langtable` in its PATTERN-leaf-packages entry.

### Test command and result format stay tier keys (D4)

`gate.tiers.<tier>.command`, `.counter` and `.results` keep naming the test command and its output parser, and a row names none of them.
`pytest-counter`'s counter joins the tier-level set unchanged.

### The sites move with no change of behaviour (D5)

Each site reads the hub's row through `gate.scoper` (the gate, the build cache, the Go extras),
or every row where it applies in every hub today:

- the shell guard's language part reads every row's shell guard extensions;
- the landing's fixer cap reads every row's build-config base names and extensions;
- the merge record's overlap (`computeOverlap` in `internal/landingshed/mergerecord.go`)
  counts package directories by the source extensions of the rows whose scope kind is `go-packages`;
- the package time budget (`owningPackageDir` and `holdsGoFile` in `internal/gatecli/budget.go`) reads the same extensions.

Only the go row sets a narrowing source (`.go`, `testdata`), so `gateslot.Config.NarrowingTrusted` stays false for none, dotnet and python.
The language-neutral entries stay fixed in their site:
the shell guard's `md`, `yaml`, `toml`, `sh` and `ps1` extensions, its python launch exemption, and the landing's `Makefile` and `gate.yaml`.
For `go`, `none`, `dotnet` and `python`, every gate, landing and shell guard result stays what it is today.
The `gateslot.Config` methods `RedFirstMode` and `NarrowingTrusted` are where the gate's reads of the hub's row start.

### Doc and term (D10)

- `docs/languages.md` (new) says what a row holds, which kinds exist, how to add a language with shared kinds alone,
  and where a new kind's registry lives; parts 2 and 3 add their groups to it.
- `docs/overview.md` gains the module line for `internal/langtable`.
- `internal/heddleengine/glossary.md` gains: **language row**: one language's entry in lym's shipped language table,
  its files, gate, farm and plan facts and the adapter kinds behind them. Never: scoper row, language profile.
- The scoper table and its row type in `internal/gateslot/scoper.go` are removed.

## Out of scope

- The farm (part 2) and plan, citation and `lym loom fmt` sites (part 3), and the tier0 literal scan, which part 3 adds once every site is moved.
- Any Python feature, hub-defined languages and hub overrides, any change to quarry.
- lym's own Go tooling: `internal/commentlint/`, `internal/testcover/`, `internal/failuretrace/`,
  the go.mod reads of `internal/weaverengine/verify.go`, `internal/websterengine/verifygate.go` and `modulePathOf` in `internal/gatecli/tierrun.go`.
- Any board entry.

## PATTERN changes

- `PATTERN-language-table` — adds: Choosing behaviour by a hub's language: only `langtable`'s rows, from its one shipped file;
  code only behind a kind a row names, one registry per concern, each covering every kind its concern declares. (test)
- `PATTERN-leaf-packages` — changes: `internal/shellguard` imports only the standard library, `internal/agentname`,
  `internal/gateslot` and `internal/langtable`, admitted for the rows' shell guard extensions.
- `PATTERN-sole-parsers`' background lists `internal/langtable` and the language table file;
  `PATTERN-code-conventions`' Language bullet names the table and PATTERN-language-table.

## Acceptance criteria

- A tier0 test loads the shipped file, finds the rows `go`, `none`, `dotnet` and `python`,
  and refuses a file with an unknown key, a duplicate row name, an undeclared kind, a shared source extension or a malformed extension;
  a row key naming a test command, counter or result format is an unknown key.
- In each package that holds a kind registry, a tier0 test fails when a kind its concern declares has no entry there.
- A tier0 test hands the gate a parsed table with an extra row naming only `none` and `whole` kinds,
  and the gate's scope and red-first treat it as the row says: whole scope, red-first unjudged.
- A tier0 test that each of the rows `go`, `none`, `dotnet` and `python` yields the values the old scoper table held for it:
  scope, own and card as diff, test unit, red-first, shared build, build cache, Go extras and narrowing source.
- The existing gate, landing and shell guard tests pass with their expectations unchanged,
  bar the constructors and lookups they reach the table through and `internal/shellguard/rows_test.go`'s import allowlist.
- Review: `docs/languages.md`, the overview module line and the glossary line exist as above.
