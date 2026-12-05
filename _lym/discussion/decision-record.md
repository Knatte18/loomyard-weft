# Decision record — language-as-config

## Goal

Adding a language to lym is one row in lym's language table, plus the glyph alphabet quarry ships for it.
Every language-aware part of lym that serves a hub repository reads that row, and Go, C#/.NET, Python and `none` become rows of the table with lym behaving for them exactly as it does today.
Code stays only for what a row cannot say as data, behind adapter kinds the row names, so a language that needs no new parser, walker or probe is a row alone.

## Scope

In scope:

- `internal/langtable` (new): the table, its one shipped data file and its parser.
- Moving every language-keyed site that serves a hub repository onto the table:
  the scoper table in `internal/gateslot/scoper.go` and the gate's scope, red-first, Go-extras and dotnet-only text in `internal/gatecli/`;
  the farm's language seams in `internal/farmwire/dependency.go`, `internal/farmlisten/language.go` and `internal/farmserve/language.go`;
  the plan's language tables and checks in `internal/planparser/`, `internal/planglyph/`, `internal/loomshed/citations.go`, `internal/loomshed/docgo.go` and `internal/batcher/boundary.go`;
  the build-config names in `internal/landingshed/fixcap.go` and the Go package overlap of `computeOverlap` in `internal/landingshed/mergerecord.go`;
  the kind implementations the row's kinds name, among them the scope kinds' `internal/impactset`, `internal/dotnetimpact` and `internal/pythonimpact`;
  the build cache in `internal/buildcache/buildcache.go` and the Go extras in `internal/beamcli/dobbyprime.go`;
  the language part of the source-file pattern in `internal/shellguard/rows.go`;
  and the formatter of `internal/loomcli/fmtverb.go`.
- The plan texts that list plan language values: `contracts/specs/loom-plan-spec.md`, `contracts/specs/loom-plan-csharp-spec.md`, `contracts/stencils/loom/loom-block-plan-overview.md` and the plan parser's unrecognized-language message.
- A tier0 scan that keeps source-extension and build-config literals inside the table and its adapters.
- `docs/languages.md` (new), the module line in `docs/overview.md`, and a glossary line.
- The mapping by which the parent rewrites the drafted python tasks.

Out of scope:

- Any Python feature: the drafted python tasks build python's red-first, farm and plan facts on the table once this lands.
- Hub-defined languages and hub overrides of a row (D1).
- The test counters and tier commands, which stay tier keys (D4).
- lym's own Go tooling, which serves Go code by design and stays exempt from the scan (D6): `internal/commentlint/`, `internal/testcover/`, `internal/failuretrace/`, the go.mod reads of `internal/weaverengine/verify.go`, `internal/websterengine/verifygate.go` and `modulePathOf` in `internal/gatecli/tierrun.go`, and the places lym runs the go tool for itself.
- Any change to quarry.

## Decisions

### D1 — One language table, shipped with lym, chosen by name

lym's languages live in one table in `internal/langtable` (new), read from one YAML data file embedded in the binary.
`internal/langtable` (new) is the file's sole parser and imports the standard library and the YAML library alone.
It refuses an unknown key, a duplicate row name, a kind its concern does not declare, a farm reference to a row that owns no farm block, a glyph alphabet name that equals another row's name or that two rows share, a source extension that two rows share, and an extension that is not lowercase letters and digits after its dot, since the shell guard joins it into a regular expression.
There is no hub override and no hub-defined language: a hub chooses its language by naming a row.
`gate.scoper` keeps its key and its Guard class, and its values are the table's row names, so `go`, `none`, `dotnet` and `python` keep their meaning and no reinterpretation or move table is needed.
`gate.farm.toolchains` names farm languages, as it does today.
A plan's front matter `language` names a row by its name or by its glyph alphabet's name, so the `csharp` of today's plans names the `dotnet` row, and an absent language reads as `go`.
Every reader compares the resolved row, never the raw front matter string, so joined parts written `csharp` and `dotnet` count as one language.
Rationale: every row field that is not plain data names code only lym ships, and a hub's tunable parts, tier commands, counters, farm toolchains, skills and rename tools, already live in `gate` and `language` config.
Bound: a row's facts feed the shell guard's refused extensions, the fixer cap's build-config refusal, the fixer cap's test files and the narrowed-gate trust;
a row adds refusals to the first two and never removes one a site holds fixed;
only a lym release changes a row.

### D2 — What a row holds

A row is one language, keyed by its name, with these groups; the exact schema is the plan writer's.

- **Files**: its source extensions, its fixture directories, the paths its tools leave that no test reads (a venv, a cache), and two build-config lists, each with its one reader:
  - the extensions the shell guard refuses a shell write to: go row `.go`, `.mod`, `.sum`; dotnet row `.cs`, `.csproj`, `.sln`, `.props`, `.targets`; python row `.py`;
  - the build-config base names and extensions the landing's fixer cap refuses: go row `go.mod`, `go.sum`, `go.work`; dotnet row `.csproj`, `.sln`, `.props`, `.targets`.

  `.fsproj` and `.vbproj` stay in the code of the dotnet scope kind and the `nuget-lock` dependency kind and join neither list,
  so `sourceFilePattern` in `internal/shellguard/rows.go` and the refusals of `internal/landingshed/fixcap.go` keep today's sets.
- **Gate**: its scope kind, whether scope `own` and `--card` run as the diff scope, its test unit noun, its red-first kind and whether red-first runs the shared build first, its build cache kind, its gate extras kind, and its narrowing source: the one source extension and fixture directory over which a gate narrowed to its scope is trusted to judge a change, absent for a row whose narrowed gate is never trusted.
- **Farm**: either a farm block of its own, or the name of the row whose farm block its runs use, or nothing for a language no farm runs.
  A farm block holds its toolchain kind, its program list, its toolchain version pattern, its program's path inside a distribution, its run settings with placeholders for the run's home, temp, RAM root and toolchain, its added flags, whether it prebuilds, its system packages, and its dependency kind.
  The farm languages are the rows that own a farm block; the `none` row names `go`'s block, as its farm language is Go today.
- **Plan**: its glyph alphabet name as quarry spells it, its test-file patterns, its plan kind and its formatter kind, each absent for a language whose plans have none.

Rationale: these are the facts the research found keyed by language across gate, farm, plan, landing and shell guard; each is a value or a choice among named kinds.
The test-file patterns sit in the plan group: the plan checks read the plan's row's patterns,
and the landing's fixer cap reads the plan's row's patterns for a recipe with a plan and the union of every row's patterns otherwise (`fixerTestFileMatcher` in `internal/loomcli/landingdeps.go`).
The python row carries none until `python-plan-glyphs` sets them.

### D3 — The adapter seam: kinds a row names, one registry per concern

The row is the one place a language picks its code, which is the single adapter seam the entry asks for.
`internal/langtable` (new) declares each concern's closed set of kind names, and a row names one kind per concern; each concern has one registry, keyed by kind, in the package that owns the concern:

- scope kind (`whole`, `go-packages`, `dotnet-projects`, `python-test-files`) in the gate's scope derivation, which also holds the dotnet-only text in `internal/gatecli/`;
  its `go-packages` kind also covers the card tiers' Go build-tag reads (`internal/gatecli/cardtiers.go`), which its scope derivation calls;
- red-first kind (`none`, `go-overlay`, `dotnet-checkout`) in the gate's red-first;
  its `go-overlay` kind also covers the Go module reads of `internal/gatecli/gomodule.go`, which its red-first calls;
- gate extras kind (`none`, `go`) in the gate, covering the guard step, `//lym:only` markers, green carry-over and the tmux prebuild;
- build cache kind (`none`, `go`) in `internal/buildcache/buildcache.go`;
- toolchain kind (`go-env`, `dotnet-sdk`) on both farm sides: the hub's probe and distribution filter, and the server's settings derived at run time, such as .NET's symlink-resolved `DOTNET_ROOT`;
  the kind's server registry entry names its cache directories by `lymdirs` constants, as `internal/farmserve`'s Go and .NET languages do today;
- dependency kind (`none`, `go-sum`, `nuget-lock`): the held-file layout in `internal/farmwire/dependency.go`, the hub's reader and archive, and the server's cache walker;
- plan kind (`none`, `go`, `csharp`) in the plan checks, covering Go's toolchain checks and method signature check and C#'s seeds and resign targets;
  its `go` kind also covers nested Go modules (`internal/planparser/nestedmodules.go`),
  the verify-package check (`internal/planparser/verifypackage.go`),
  the export-name and target-directory Go unit reads (`internal/planparser/exportname.go`, `internal/planparser/targetdirs.go`)
  and the reference checks of `internal/planglyph` (`buildenv.go`, `callercoverage.go`, `deleteorder.go`, `typesload.go`).
- formatter kind (`none`, `go-format`) in `lym loom fmt`.

A kind named `none` or `whole` takes no code, so a row with no farm block that names only such kinds adds a language with no Go change.
A row with a farm block always names a toolchain kind, so a farm language needs one unless an existing kind fits it.
`lym loom fmt` refuses a file of a row whose formatter kind is `none`, or of an extension no row holds, naming the language or extension and that lym ships no formatter for it.
Each consumer that loads a hub's config receives the table or its row as a value from the call that loads that config, and no such decision site reads a package-level table, so a test hands such a consumer a table it parsed itself.
The farm server and the shell guard load no hub config, and read the embedded table through the one load of it in `internal/langtable` (new).
The shell guard does so through a new admission of `internal/langtable` (new) in its PATTERN-leaf-packages entry, rather than through `internal/gateslot`, which the entry admits for environment-variable names alone.
Rationale: one registry per concern keeps each adapter in the package whose boundary already owns that concern, so plan packages import no farm code and the farm imports no gate code.

### D4 — Test command and result format stay tier keys

`gate.tiers.<tier>.command`, `gate.tiers.<tier>.counter` and `gate.tiers.<tier>.results` keep naming the test command and its output parser, independent of the hub's language, and a row names none of them.
The entry's test command and result format are met by these tier keys, which a hub already sets per tier and a new language needs no row field for.
Rationale: a counter reads a runner's output, and one hub runs tiers of several runners, as lym's own Go tiers run tests that drive `dotnet`.
The drafted `pytest-counter` adds its counter to the tier-level set unchanged.

### D5 — The sites move onto the table with no change of behaviour

Every site named in `## Scope` but the kind implementations reads the table, its row or its kind's registry entry, and no such site compares a language name or a source extension outside them.
Each site reads one of four things, chosen by what it reads today:

- the hub's row, through `gate.scoper`: the gate, the build cache, the Go extras and the farm route;
- the plan's row, through its front matter: the plan checks and card seeds;
- the row whose source extensions hold a file's extension: `lym loom fmt`, which takes file paths and no plan;
- the rows in sites that apply in every hub today:
  - the shell guard's language part reads every row's shell guard extensions;
  - the landing's fixer cap reads every row's build-config base names and extensions,
    and for its test files the plan's row's patterns for a recipe with a plan and the union of every row's patterns otherwise,
    so python's patterns, when `python-plan-glyphs` sets them, join the fixer cap's union in every hub;
    a plan's row with no test-file patterns reads every path as a test file, as a `none` plan and a plan that does not parse do today, and adds nothing to the union;
  - the citation check accepts as a glyph unit a file whose extension is a source extension of any row with a glyph alphabet,
    and keeps its Go package walk behind the go row's source extension and fixture directory, so a dotnet hub's record citations resolve as today;
  - the merge record's overlap counts package directories by the source extensions of the rows whose scope kind is `go-packages`,
    so it counts Go package directories in every hub as today;
  - the package time budget's owning package of a file (`owningPackageDir` and `holdsGoFile` in `internal/gatecli/budget.go`) reads the same extensions, so it attributes a file to its Go package in every hub as today;
  - the doc-go-unlisted check of `internal/loomshed/docgo.go` reads the same extensions, so it checks Go package doc files in every plan as today.

Only the go row sets a narrowing source (`.go`, `testdata`), so `gateslot.Config.NarrowingTrusted` stays false for none, dotnet and python.
The language-neutral entries stay fixed in their site: the shell guard's `md`, `yaml`, `toml`, `sh` and `ps1` extensions, and the landing's `Makefile` and `gate.yaml`.
The shell guard's python launch exemption stays in the shell guard's table, which names launchers, not source files.
For `go`, `none`, `dotnet` and `python`, every gate, farm, plan, landing and shell guard result stays what it is today,
bar one: a plan naming `dotnet` or `python` is accepted from now on, as D1 makes a row's name valid.
Rationale: the task re-seats existing behaviour, and a re-seat that changes a result hides a regression inside a refactor.

### D6 — A scan keeps language literals inside the table and its adapters

A tier0 test scans every non-test Go file under `internal/` and `cmd/` for a string literal equal to a row's source extension, shell guard extension, or build-config base name or extension, such as `".go"`, `".cs"`, `".py"`, `"go.mod"` or `".csproj"`.
Its exempt set is `internal/langtable` (new), each file that holds a D3 registry entry or implements a kind, the packages that implement a scope kind (`internal/dotnetimpact`, `internal/pythonimpact` and `internal/impactset`), `internal/testkit/`, and the Go tooling named out of scope, each listed by package-qualified path in the test.
A kind implementation keeps its literals and reads none from the row, since its code is that kind's language alone;
every other site named in Scope reads its literals from the row.
Every non-test file that holds such a literal is in that exempt set or is a site D5 gives a reading, so the scan passes on the tree this task leaves.
Row names are not scanned, since `"go"` and `"none"` are also ordinary literals across the tree, such as the go program lym runs for itself and unrelated `none` values.
Rationale: PATTERN-code-conventions already forbids hard-coded languages; the scan makes the file-level half of that rule a check, so the next language cannot be added by an extension branch in a caller.
Bound: the scan matches whole literals only, so a row-name branch, a literal built at run time, and a literal holding an extension inside a longer string, such as a pattern or glob, pass it, and review still reads such a site.

### D7 — The farm server reads the same table from its own build

The farm server runs exactly the rows of its own embedded table that own a farm block, and the wire gains no field for a row.
Rationale: a held farm takes no run of a hub until it runs the `lymfarm` build installed beside that hub's `lym`, since the hub sends that build to a farm whose hello names another (`internal/farmlisten/update.go`).
Bound: the two tables match while `lym` and `lymfarm` come from one deploy.
A `lymfarm` older than its `lym` beside it refuses a language its table lacks with today's provisioning error naming the language, and deploying both together is the way forward.
A row with no farm language keeps its tiers on this machine through the farm route's existing reason for a language no farm runs.

### D8 — quarry stays as it is

A row's glyph alphabet name is quarry's own name for the alphabet, and lym parses a plan's glyphs with the row's alphabet.
lym asks quarry nothing about extensions, since quarry v0.4.0 keeps its extension map internal and lym's rows carry their own source extensions.
Adding quarry's Python alphabet is then the python row's glyph name, its plan facts and a `go.mod` bump, which `python-plan-glyphs` does once quarry tags v0.5.0.
Rationale: the board's python project has quarry own the glyph grammar and lym take it as quarry exposes it.

### D9 — The drafted python tasks are rewritten against the table by the parent

Once this Sketch is approved, `ly:orch` rewrites the drafted python tasks' bodies and stored records, and this run changes no other entry:

- `pytest-counter` stands, its counter joining the tier-level set of D4.
- `python-red-first` adds a red-first kind and names it in the python row, in place of editing a scoper-table row.
- `python-farm-toolchain` writes the python row's farm block as data and adds a toolchain kind; its part for every language's unheld toolchain stays as written.
- `python-farm-deps` adds a dependency kind with its layout, reader and walker, and names it in the python row.
- `python-hub-docs` stands, naming the python row where it describes python's settings, and adds python's line to `docs/languages.md` (new).
- `python-plan-glyphs` shrinks to the python row's glyph name, test-file patterns and a plan kind for card seeds, plus the quarry bump; its part that makes every plan check read a language table row is this task's.

Rationale: the operator stopped python work until this design exists and asked that the drafts be rewritten against it; the mapping keeps each draft's delivery and drops only the per-language branches the table replaces.

### D10 — The table's doc and term

`docs/languages.md` (new) says what a row holds, which kinds exist, how to add a language with shared kinds alone, that a farm language needs a toolchain kind, and where a new kind's registry lives.
`docs/overview.md` gains the module line for `internal/langtable` (new).
`internal/heddleengine/glossary.md` gains this line: **language row**: one language's entry in lym's shipped language table, its files, gate, farm and plan facts and the adapter kinds behind them. Never: scoper row, language profile.
The scoper table and its row type in `internal/gateslot/scoper.go` are removed, so no code keeps the ruled-out name.
Rationale: the operator's goal is that adding a language is easy, which needs the steps written where an implementer looks.

### Added after Discussion (arbiter, 2026-12-05): pytest-counter is a running peer; neither run waits on the other

Decision: D9's pytest-counter line is corrected: pytest-counter is not a draft but a task already running in Weave, released before this task, that changes internal/gateslot (tier validation), internal/gatecli (the JUnit reader, the pytest counter, the gate's --junit-xml word and farmBar's junit row), internal/farmwire (the JUnit variable constant, the results-chunk frame and the request field) and internal/farmserve (the run's JUnit file and its send). Neither run waits on the other and no board dependency is added: every part pytest-counter adds is keyed by a tier's counter or results key, which D4 keeps outside the row, or is language-neutral farm wire, so nothing of it moves onto the table whichever run lands first. This task's plan is written against the tree as it stands when the plan is written, which holds pytest-counter's code once it lands; it re-seats only the language-keyed sites named in Scope and leaves pytest-counter's counter, results and JUnit wire lines as they are. Whichever run lands second merges onto the first's changes in those four packages. The writer replaces D9's pytest-counter bullet with: pytest-counter runs on, its counter joining the tier-level set of D4, and adds under Open risks: pytest-counter and this task both change internal/gateslot, internal/gatecli (farmBar among them), internal/farmwire and internal/farmserve, so the run that lands second merges onto the other's lines in those packages.

Rationale: D4 already settles that a test counter and results format are tier keys no row names, and pytest-counter's plan (cards 01 to 08) adds only tier-keyed counting and language-neutral farm results wire, so the two designs do not conflict and only their edits overlap in shared files, which the later landing's merge resolves. D9 says this run changes no other entry, so it neither holds nor re-orders the running peer; pytest-counter was released before the board entry's operator decision stopped further python work.

## Constraints

- PATTERN-code-conventions: no language is hard-coded outside a table keyed by name; D1, D3 and D6 make the table that rule names, and existing literals are debt each moved site pays.
- PATTERN-sole-parsers: the table's data file is a new on-disk format, so `internal/langtable` (new) is its sole parser and joins the background's list.
- PATTERN-config-layers: no config key, layer or meaning changes; `gate.scoper` keeps its values, so no reinterpretation or move table ships.
- PATTERN-test-only-code: the table reaches every consumer that loads a hub's config as a value (D3), so the tests that hand a parsed table need no production function only tests call.
- PATTERN-leaf-packages: `internal/shellguard` imports a closed set; it is widened to admit `internal/langtable` (new), which imports only the standard library and the YAML library (D3).
- PATTERN-lym-files: a farm language's cache directories stay named by `lymdirs` constants, which its toolchain kind's server registry entry names (D3).
- quarry v0.4.0's glyph package implements the alphabets `go` and `csharp`, and its parse refuses any other name as an unsupported language; its extension map lives in quarry's internal engine package and is not exported (quarry v0.4.0 source in the module cache).
- Today's scoper rows `go`, `none`, `dotnet` and `python` hold the facts D2's gate group restates, and `none` runs its farm tiers as Go (`internal/gateslot/scoper.go`).
- A held farm whose hello names a build other than the `lymfarm` beside the hub's `lym` is marked down and sent that build before it takes a run (`internal/farmlisten/update.go`).

## Auto-mode assumptions

- The table ships with lym and takes no hub override (D1), so adding a language takes a lym release; the entry's Open list names shipped with lym as one option beside hub config and a hub override, and a shipped table keeps every row field that names code inside the release that ships that code.
- `gate.scoper` keeps its name rather than moving to the `language` module (D1).
- Test command and counter stay tier keys (D4).
- The formatter joins the row although the entry's list does not name it, since it keys on language (D2, D3).
- commentlint stays Go tooling rather than taking a row field, since it lexes Go (Scope).
- The parent, not this run, rewrites the python drafts (D9).

## Open risks

- The python drafts' stored records cite the scoper table's python row, and `python-plan-glyphs` still claims the table-driven plan checks D5 puts in this task; until the parent rewrites them per D9, a released draft would plan against code this task removes and repeat this task's work.

## Acceptance criteria

- D1, D2, D4: a tier0 test in `internal/langtable` (new) loads the shipped file and finds the rows `go`, `none`, `dotnet` and `python`, and refuses a file with an unknown key, a duplicate row name, an undeclared kind, a farm reference to a row without a block, a colliding glyph name, a source extension two rows share, or an extension that is not lowercase letters and digits after its dot; a row key naming a test command, counter or result format is an unknown key, so D4's tier keys stay out of the row.
- D1: a tier0 test that a plan whose front matter names `csharp`, `dotnet`, `go` or no language resolves to the row it names, that a plan naming `python` resolves with glyph checks off, that a name no row carries is refused, and that joining parts written `csharp` and `dotnet` succeeds.
- D3: in each package that holds a kind registry, a tier0 test fails when a kind its concern declares has no entry there.
- D3: a tier0 test hands the consumers a parsed table with an extra row that names only `none` and `whole` kinds and no farm language or glyph alphabet, and the gate's scope, red-first, farm route and plan language checks each treat it as the row says: whole scope, red-first unjudged, the run local with its reason, glyph checks off.
- D3: a tier0 test that `lym loom fmt` refuses a file of a row whose formatter kind is `none` and a file of an extension no row holds, naming each.
- D5: the existing tests of the gate, farm, plan, landing and shell guard packages pass with their expectations unchanged, bar the constructors and lookups they reach the table through and the shell guard's import allowlist (`internal/shellguard/rows_test.go`), which gains `internal/langtable` (new).
- D5: a tier0 test that each of the rows `go`, `none`, `dotnet` and `python` yields the values the old scoper table held for it: scope, own and card as diff, test unit, red-first, shared build, farm language, build cache, Go extras and narrowing source.
- D6: the tier0 scan fails on an added non-test file outside its exempt set that holds a row's source extension or build-config name as a string literal, and passes on the tree this task leaves.
- D7: a tier0 test in the farm server that the languages it runs are exactly the shipped table's rows that own a farm block.
- D8: a tier0 test that every row's glyph alphabet name is one quarry's glyph parse implements.
- Review: D9 — this run's diff changes no board entry.
- Review: D10 — `docs/languages.md` (new) states the row's groups, the kinds per concern, the steps to add a language with shared kinds alone, that a farm language needs a toolchain kind, and where a new kind's registry lives; `docs/overview.md` carries the `internal/langtable` (new) module line; the glossary carries the language row line.
- Review: D1 — `contracts/specs/loom-plan-spec.md`, `contracts/specs/loom-plan-csharp-spec.md`, `contracts/stencils/loom/loom-block-plan-overview.md` and the plan parser's unrecognized-language message say a plan's language is a language row's name or its glyph alphabet's name.

## PATTERN changes

- `PATTERN-language-table` — adds: Choosing behaviour by a hub's language: only `langtable`'s rows, from its one shipped file; code only behind a kind a row names, one registry per concern, each covering every kind its concern declares. (test)
- `PATTERN-leaf-packages` — changes: `internal/shellguard` imports only the standard library, `internal/agentname`, `internal/gateslot` and `internal/langtable` (new), admitted for the rows' shell guard extensions.

## Notes for the plan writer

- `PATTERN-sole-parsers` changes only in its background, which lists `internal/langtable` (new) and the language table file; `PATTERN-code-conventions` changes only in its background's Language bullet, which names the table and PATTERN-language-table.
- The scan of D6 can follow the AST scans `internal/testkit/scankit` already serves.
- The `gateslot.Config` methods that read the scoper row today, `gateslot.Config.RedFirstMode` and `gateslot.Config.NarrowingTrusted`, are where the gate's reads of the hub's row start.
