# Decision record — TypeScript support in lym through the language table

## Goal

A TypeScript hub gets what Go, .NET and Python hubs get:
gated runs whose computed, base and card calls narrow to the tests a change reaches,
a red-first check that judges a bug fix's tests on the merge base,
plans whose cards cite TypeScript code by quarry glyph,
and gate tier runs on the farm.

The operator's bar (2026-12-07): after Python, adding a language must be mostly a table row and quarry's alphabet.
This record lists every place where Python needed, or TypeScript would need, code beyond new kinds and its row,
and treats each as a defect in the language table, fixed here so the next language needs no such code (D3 to D8).
The TypeScript row and its new kinds (D1, D2, D9 to D15) are then built on the fixed table.

## Scope

In:

- The language-table defects of D3 to D8, each fixed for every existing row.
- The `typescript` row and its kinds: scope, red-first, counter, farm toolchain and farm dependencies.
- quarry's `typescript` glyph alphabet in plans, through the quarry pin bump to v0.6.0.
- A TypeScript lens set, `docs/typescript-hub.md` (new) and the doc updates of D17.

Out:

- JavaScript sources (`.js`, `.jsx`, `.mjs`, `.cjs`): quarry's alphabet covers none of them.
- pnpm, yarn and bun locks, jest, mocha and `node:test`: a hub on them has no counter for its tiers,
  and its farm runs stay local through D13's local cause.
- A TypeScript formatter, build cache or gate extras: the row names `none` for each.
- A rename tool for TypeScript symbols: a TypeScript hub configures none, so a plan's symbol Rename pair is refused,
  as on any hub whose `language.rename_tools` is empty.
- A guard on `node` or `npx` like the `shuttle.deny_python` guard.

## Decisions

### D1 — The typescript row covers npm and vitest projects

The row is named `typescript`, and a hub picks it with `gate.scoper: typescript`.
Its source extensions are `.ts`, `.tsx`, `.mts` and `.cts`, the four quarry's alphabet parses; `.d.ts` files are `.ts` files.
The supported setup is an npm project locked by `package-lock.json` at the worktree root and tested by vitest,
with the install and the type check as the hub's `gate.build` step (D2).
npm workspaces run on the farm (D13), and their computed calls run whole (D9).

Rationale: npm ships inside the Node distribution and its lock holds each tarball's URL and sha512 integrity,
the shape the uv-lock and nuget-lock kinds already serve; vitest writes JUnit and runs TypeScript with no extra package.

### D2 — The row's values

- `files`: `source_extensions` as D1; `fixture_dirs: []`; `tool_paths: [node_modules, coverage, .vitest]`,
  where `.vitest` is the directory vitest's `json`, `junit` and `html` reporters write to by default
  (vitest.dev reporters page, v5.1.2) and vitest's cache lies under `node_modules/.vite`, Vite's default `cacheDir`;
  `shell_guard_extensions` the four source extensions;
  `build_config.base_names: [package.json, package-lock.json, tsconfig.json]`, `extensions: []`.
- `gate`: `scope: typescript-test-files` (D9), `own_as_diff: true`, `card_as_diff: false`, `test_unit: test file`,
  `red_first: typescript-checkout` (D10), `red_first_shared_build: false`, `build_cache: none`, `extras: none`, no `narrowing`.
- `plan`: `glyph_alphabet: typescript` (added by D15), `kind: none`, `formatter: none`,
  `test_files.name_suffixes` the `.test` and `.spec` forms of each source extension
  (`.test.ts`, `.spec.ts`, `.test.tsx`, `.spec.tsx`, `.test.mts`, `.spec.mts`, `.test.cts`, `.spec.cts`),
  `name_prefixes: []`, `dir_suffixes: []`.
- `farm`: `toolchain: node-dist` (D12), `programs: [node, npm]`, `version_pattern: '^v[0-9]+\.[0-9]+\.[0-9]+$'`,
  `program_path: bin/node`, `go_flags: []`, `prebuilds: false`, `system_packages: []`, `dependencies: npm-lock` (D13, D14),
  and `run_settings` `npm_config_offline=true`, `npm_config_audit=false`, `npm_config_fund=false`,
  `npm_config_update_notifier=false` and `npm_config_logs_dir={temp}/npm-logs`.

The plan kind is `none` because a TypeScript glyph's unit is the file's own path, so D4's path seeding covers its cards.
The hub's `gate.build` command installs when `package.json` or the lock is newer than the last install, and type checks:
`{ [ -f node_modules/.package-lock.json ] && [ ! package-lock.json -nt node_modules/.package-lock.json ] && [ ! package.json -nt node_modules/.package-lock.json ]; } || npm ci --ignore-scripts && npx tsc --noEmit`,
with `shared_build: true` on the vitest tiers.
`npm ci` removes `node_modules` before it installs, and gate calls of one worktree with different words run side by side;
since npm writes `node_modules/.package-lock.json` as it installs, a call whose `package.json` and lock are not newer keeps the installed `node_modules`,
so it never deletes the packages a concurrent call of the worktree reads.
`package.json` is in the guard so that a `package.json` out of step with the lock fails `npm ci` on this machine as it does on the farm.
Unverified: that `npm ci` writes that hidden lock, as npm 7 and later do; D14's real-npm test pins it,
and if it does not, the guard never holds and every call reinstalls, as with a bare `npm ci`.
Bound: a lock change while another gate call of the worktree runs reinstalls under that call:
its vitest tiers fail, and a red-first test file that then fails to load can read red by D10 step 2, so its red-first check can pass falsely.
A tier placed on this machine runs the build in the worktree, which makes the worktree's `node_modules` that the tiers and D10's red-first link read;
a tier placed on the farm runs it in the farm run's tree instead, installing offline from the run's npm cache (D14),
so the farm needs no install step of its own and the worktree gets no `node_modules` from that call.
On a hub whose vitest tiers run on the farm, the worktree's `node_modules` comes from D10's red-first build
or from a tier run on this machine, such as a call with `--host local` or a local rerun after a farm attempt.
Bound: a vitest tier without `shared_build: true` gets no `node_modules` on the farm and fails there; D17's hub doc names the setting.
The type check sits in the build since vitest strips types and a type error fails no test.

### D3 — The test counter becomes a declared concern

`internal/langtable` declares the counter kinds `go-json`, `vstest`, `pytest` and `vitest`,
and beside each the results format its tier must set (none, `trx` or `junit`) and whether it may keep a test cache.
`internal/gateslot` validates a tier's `counter`, `results` and `test_cache` from those declarations,
replacing its hard-coded name switch and pairing checks.
`internal/gatecli` holds one registry, `counterKinds`, keyed by counter kind, whose entry:

- builds the counter;
- writes the word that asks the runner for its results file;
- refuses a call's own words after `--` that already set the results file, replacing `conflictingResultsWord`'s switch;
- reads a finished invocation's results and exit code.

`newCounter`'s switch, the pytest `--junit-xml=` word used for every JUnit tier,
the `*pytestCounter` type assertions and the `counterVSTest` comparisons all go through the entry.
The farm wire's `JUnitResults` boolean (`internal/farmwire/runmessages.go`) becomes the tier's results format by name.
Each counter kind's declaration also states what farm placement needs:
whether its counts come from console output, so more than one invocation keeps the tier local,
whether a results file keeps the tier local, and whether its results file allows only one invocation.
`farmcore.RunFacts` carries those declared facts in place of its `VSTest` and `JUnitResults` fields,
set in `internal/gatecli/farmroute.go` from the declaration, so `RunBar` names no counter.
Each part that changes a wire message's shape raises `farmwire.ProtocolVersion` by one,
so a farm and a hub of different protocols refuse each other as today.
A hub's existing `counter` and `results` values keep their names and meaning, so no config reinterpretation ships.

### D4 — Card seeds are language-neutral

A plan kind's registry entry may supply a seeder: the card seeds a test scoper starts from,
each naming a file or a unit the kind maps to files.
The `seedsCSharp` and `seedsPython` flags in `internal/planparser/plankind.go` go;
the `csharp` and `python` entries keep their current mapping as their seeder.
A plan of kind `none` seeds through the seeder of the hub row's plan kind;
when that kind is `none` too, it seeds by path: every card path, and every glyph whose unit is a source file of the hub's row.
A kind with no seeder, as `go`, seeds nothing, and the `go-packages` scope keeps reading cards by package.
The scope kinds read seeds of this one shape, so `deriveDotnetScope` and `derivePythonScope` lose their per-language seed types.

Rationale: a third language would otherwise add a third flag, seed type and seed function.
A `none` plan on a .NET or Python hub keeps today's seeds.

### D5 — No named glyph alphabet outside the alphabet registry and the plan kinds

Every branch on a named alphabet other than Go moves behind the plan kind that owns it or `alphabetCodes`:

- the `glyph-malformed` hint names every other row whose alphabet parses the entry, read from the table, not C# alone;
- `checkRenameNamespacePair` runs for a plan kind whose entry says a slash-free self glyph names no path, today `csharp`;
- the batcher's re-sign filter reads the plan kind's `resignsMembers` alone, dropping its comparison with quarry's C# alphabet;
- `ParseMintedCSharpID` moves into the `csharp` plan kind's code.
  It has callers in `internal/planparser/targetdirs.go` and `internal/planglyph/resign.go`.
  The `targetdirs.go` fallback, which runs for every glyph-language plan, goes behind the plan kind
  as a parse of a minted id that the csharp kind supplies and other kinds lack;
  the `resign.go` callers reach it through the csharp plan kind's re-sign code.

A tier0 scan fails on a reference to one of quarry's alphabet constants other than Go's
in a non-test Go file under `internal/` or `cmd/`,
outside `internal/planglyph/alphabet.go` and the files implementing a plan kind, each exempt file listed by path in the test.
Bound: the Go alphabet constant stays unscanned, because quarry spells every path in the Go unit alphabet whatever the language,
so a Go-only branch keyed on it is caught by review, not the scan.

### D6 — Farm dependency directories and settings belong to the dependency kind

`internal/lymdirs` names one farm dependency root under the farm's RAM root and one hub fetch root under the farm directory;
each dependency kind keeps its files in a subdirectory named after its kind.
`FarmPythonWheelsDirName` and `FarmFetchedWheelsDirName` give way to them.
A server dependency kind's existing `settings` method points a run at its directory, as nuget-lock's does today:
uv-lock's sets `UV_FIND_LINKS`, so the python row's `run_settings` no longer spell `{root}/pythonwheels/wheels`.
A kind that points each run at a directory of its own does so through D14's run-preparation method instead, as npm-lock does.
The wheel-named shared code becomes neutral: the gate's farm wheel directory, the `Cache` field of `farmlisten.DependencySource`,
and the trim item of held wheels, which becomes a held item of listed parts any kind fills.
The farm server removes the old `pythonwheels` directory of its RAM root as it starts,
and the hub removes its old fetch root, the `wheels` directory under the farm directory (`farmWheelDir`), before its first fetch;
a hub's wheels under the old name are fetched again once.
A shared cache directory that `linkSharedCaches` points the RAM root at, a test option, keeps its old `pythonwheels` namesake.

### D7 — Stencils, recipes, templates and docs speak of the hub's row, not a fixed list of languages

- The plan overview block names the hub's own row name and alphabet through a rendered value, in place of its list of
  `go`, `csharp` and `none` and its C#-only advice.
- The red-first prose of `contracts/stencils/darn/darn-template-write.md`, the darn recipe's red-first comment
  and `loomshed.NewRedFirstGate`'s comment say the check judges the tests by the hub row's red-first kind
  and passes unjudged on a row whose kind is `none`, in place of "a hub whose scoper is neither go nor dotnet".
- `internal/gateslot/template.yaml` describes `counter` and `results` from D3's kinds,
  and its scoper comment names every row.
- `docs/languages.md`'s "Adding a language" lists every step a language takes:
  the row, a kind per concern, the alphabet's `alphabetCodes` entry, a counter kind when no counter fits,
  a lens set, and a hub doc.

Rationale: the stencil and comment lists were already stale for Python; a rendered or row-neutral text cannot go stale again.

### D8 — The import closure is shared, and a language adds an import reader

The language-neutral part of `internal/pythonimpact` moves to `internal/importimpact` (new):
the diff derivation, the drop of the row's `tool_paths` and inert paths, the closure from changed or seeded files,
the selection of test files by the row's `plan.test_files`, the Whole fallbacks, among them a changed path that is
not a source file of the row, and the scan's skipped directories.
A language supplies an import reader: the specifiers a file imports, how one resolves to files,
which further changed files force Whole, which files select every test below them, as `conftest.py` does,
which files and directories are test-side for red-first (D10), and any path drops of its own.
`internal/pythonimpact` keeps Python's reader, its `.pyc` and `pyvenv.cfg` drops and `ChangedTests`,
and its derivations are unchanged.

Rationale: the closure and fallbacks are most of a scope kind's code;
with them shared, TypeScript's scope kind is a reader, and the next language's is too.

### D9 — The typescript-test-files scope kind

Its reader is a new package, `internal/typescriptimpact` (new), on D8's core:

- It reads the string specifiers of `import ... from`, `export ... from`, side-effect `import '...'`,
  `import('...')` with a literal argument and `require('...')` with a literal argument, with comments and other strings dropped.
- A relative specifier resolves as TypeScript's `bundler` module resolution does:
  the path as written, then with each source extension, then its `index` file;
  a `.js` ending also tries `.ts` and `.tsx`, `.mjs` tries `.mts` and `.cjs` tries `.cts`
  (typescriptlang.org modules reference, its extension substitution table, read with TypeScript 6.0 current).
  The page gives no order for the as-written, extension and `index` tries; the reader tries all three and adds every file found.
- A specifier that matches a `compilerOptions.paths` pattern of the tier dir's `tsconfig.json`
  resolves through the pattern's targets, against `baseUrl` when set and else against the `tsconfig.json` that declares `paths`
  (same page), as a relative one does;
  the reader follows that file's `extends` chain through relative paths.
- Any other bare specifier is a package and adds no edge.

The reader follows the resolution the `gate.build` type check enforces, not vitest's runtime resolution through Vite.
Vite reads tsconfig `paths` only under `resolve.tsconfigPaths: true`, default false, and otherwise maps aliases through `resolve.alias`;
its docs do not settle whether it resolves `./foo.js` onto `./foo.ts` (vite.dev shared options and features pages, v8.4.1).
- A test file is one whose base name ends in a row `test_files` suffix.

Besides D8's shared cases, the derivation runs Whole, with the reason, when:

- a changed path is a runner configuration file, `vitest.config.*`, `vite.config.*` or `vitest.workspace.*`;
- the tier dir's `tsconfig.json` `extends` a package,
  or any other `tsconfig*.json` in the tier's `dir` or below it, outside the row's `tool_paths`, sets `paths` or `baseUrl`;
- the root `package.json` sets `imports` or `workspaces`.

Bound: the closure misses a file reached only through a computed specifier, a vitest `setupFiles` entry,
a file a test reads by path, a test outside the row's suffixes, an alias declared only in Vite's `resolve.alias`,
which reads as a package, and an import Vite resolves to a file TypeScript's resolution does not reach;
the whole gates catch those, as Python's bound says.
A workspaces hub runs every computed call whole.

### D10 — The typescript-checkout red-first kind

It runs the diff's changed test files the head still holds in a checkout of the base,
the changed test-side files keeping their working-tree text, with the worktree's `node_modules` linked in,
once per tier of the key that holds `{targets}` and has counter `vitest`.
The worktree's `node_modules` is the one the hub's `gate.build` made (D2).
When the worktree root holds none, as a fresh worktree of a hub whose vitest tiers run on the farm does,
the check first runs the hub's `gate.build` once on this machine in the worktree, not the checkout, and then links.
When that build fails, the check fails with the build's failure as its cause;
when the worktree still holds no `node_modules` after it, the check fails with a cause naming the missing `node_modules`
and, as the way forward, a `gate.build` that installs the lock, as D17's hub doc gives it.
Bound: the build and the run it serves meet D2's lock-change bound like any other gate call of the worktree.

Today no code skips the build in a red-first checkout:
`buildsFirst` (`internal/gatecli/build.go`) reads only the tier's `shared_build`,
and the checkout replaces the root the build's `dir` resolves against (`checkoutRoot`, `internal/gatecli/run.go`),
so Python red-first runs `gate.build` in the checkout against the linked `.venv`,
though `docs/python-hub.md`'s Red-first section says it does not.
The check starts reading `red_first_shared_build`: a row whose field is false runs no shared build in the checkout,
so `tsc` never judges the base, and Python red-first stops running its build in the checkout, which makes that doc's claim true of the checkout;
the `dotnet` row, whose field is true, keeps its build.
That build is what gives a red-first run of a Python worktree with no `.venv` an environment today,
since `linkVirtualEnvironments` (`internal/gatecli/redfirstpython.go`) links no `.venv` the worktree lacks;
so `python-checkout` takes the rule above for the worktree root's `.venv`:
when the root holds none, the check runs `gate.build` once on this machine in the worktree before it links,
and fails with the build's failure, or with a cause naming the missing `.venv` and a `gate.build` that makes it, as `docs/python-hub.md` gives it.

The tier's JUnit `classname`s are relative to the tier's `dir`, which must be vitest's root, and are joined to it
before they are matched with the diff's worktree-relative paths.
Bound: a tier whose vitest root differs from its `dir`, through a config `root`, `test.projects` or a workspace file,
gets no judged red-first and reads unjudged.
When the JUnit file holds testcases and none of their joined classnames matches a test file the run selected,
the unjudged message names the vitest root as the cause;
when it holds no testcase of a selected file at all, the message names the load-failure bound below instead.
The judgement, in order:

1. no readable JUnit file: the run judged none of its tests and fails, as a `python-checkout` run does;
2. a testcase of a changed file fails or errors, or a testsuite of that file records a failure or error: red;
3. no testcase of a changed file ran: unjudged;
4. otherwise green.

The checkout, the worktree build when the linked directory is missing, the link, the per-tier run and the JUnit judgement
shared with `python-checkout` move to one neutral helper in
`internal/gatecli` that both kinds call; `python-checkout`'s selection by node id is unchanged.
The helper takes the test-side rule from the language's import reader (D8), not from a Python constant:
Python's reader names `conftest.py` and the row's `dir_suffixes` directories,
and TypeScript's names every file under a directory called `test`, `tests` or `__tests__`,
so a changed helper there keeps its working-tree text without becoming a test file of the row.
vitest's docs do not say how its JUnit file records a test file that fails to load (vitest.dev reporters page, v5.1.2);
D11's recording pins it.
Bound: when vitest records neither a testcase nor a failing testsuite for such a file, that file reads unjudged by step 3,
so a fix whose new test imports a module only the fix adds reads unjudged, unlike Python, where a collection error counts red.
Bound: a test file that only edits old tests which still pass on the base reads as green, as on any kind.

### D11 — The vitest counter

The `vitest` counter kind's results format is `junit`.
Its word asks vitest for the JUnit file while keeping its console reporter:
`--reporter=default --reporter=junit --outputFile.junit=<file>`, documented on vitest.dev's CLI and reporters pages (v5.1.2).
It counts and names failures from the JUnit file through the JUnit reader `internal/gatecli/junit.go` already has.
vitest's JUnit `testcase` `classname` is the file's path relative to vitest's root and its `name` the full title,
describe blocks joined by ` > ` (vitest.dev reporters page, JUnit reporter defaults).
A run that writes no readable JUnit file fails as an unread run, as a pytest tier's does.
A narrowed invocation, one that hands the tier a share of its test files on a computed, base or card call,
also gets `--passWithNoTests` (vitest.dev CLI page, v5.1.2: "Pass when no tests are found"),
so a share whose files the tier's `include` globs do not match passes with zero tests, as a pytest tier does;
a whole or red-first invocation never gets it, and D10 step 3 judges a red-first run that ran no test.

### D12 — The node-dist toolchain kind

Hub side: `node --version` names the toolchain, `v` and three numbers, as the row's pattern spells.
The distribution root is the directory two levels above the resolved `node` program, laid out as the official
nodejs.org Linux tarball: `bin/node`, npm's package at `lib/node_modules/npm`, and the tarball's top-level `LICENSE`.
That layout is read from Node's build, not from an archive listing:
Node's install script, https://github.com/nodejs/node/blob/main/tools/install.py, puts `node` in `bin/`
and links `bin/npm` and `bin/npx` into npm's package under `lib/node_modules/npm`,
and the `binary` target of Node's Makefile, https://github.com/nodejs/node/blob/main/Makefile, copies `LICENSE` to the top level.
A root of `/usr` or `/usr/local`, a root lacking that layout, or a `node` that is a version manager's shim
keeps the run local, with a cause naming an official Node tarball, nvm or fnm as the way forward.
Bound: the layout does not prove a self-contained binary; a Homebrew-on-Linux keg or a source build with the same layout
whose `node` links shared libraries the farm lacks fails on the farm instead of staying local;
such a hub moves to an official Node tarball, or keeps its runs local through the tier's `farm: false` or `gate.farm.toolchains`.
The distribution sent holds `bin/node`, `bin/npm`, `bin/npx` and `lib/node_modules/npm` alone.
Server side: the row's `program_path` and `version_pattern` locate it, with no cache or home directory of its own.
Symlinks in the distribution, such as `bin/npm`, travel as the uv-python kind's interpreter symlinks already do.

### D13 — The npm-lock dependency kind, hub side

It reads `package-lock.json` at the worktree root, `lockfileVersion` 2 or 3, through its `packages` map.
It reads every entry whose key holds a `node_modules/` path segment at any depth, such as `packages/a/node_modules/lodash`,
and skips the root entry (key `""`), the workspace package entries (keys with no `node_modules/` segment)
and every entry with `link: true` or `inBundle`.
It skips an entry whose `os`, `cpu` or `libc` excludes the farm: Linux, glibc,
and this machine's architecture, as the uv-lock kind already assumes, named as Node's `process.arch` names it
(Go's `amd64` is `x64`, `arm64` is `arm64`).
Each other entry needs an `https` `resolved` URL and a `sha512` `integrity`.
Its `farmwire.Dependency` names the package in `Name` and, in `Version`, the version and the hex sha512 digest,
folded by a farmwire function as `WheelVersion` folds a CPython tag, so the wire's shape is unchanged.
The hub fetches each tarball the farm lacks into npm-lock's fetch directory (D6), checks its sha512 and sends it.
The run stays local, with a cause naming the entry, when the lock is absent or of version 1,
or an entry has a git, file or other non-registry source, or no sha512 integrity,
and with a cause naming the entry and its registry host when the tarball fetch is refused with 401 or 403.

### D14 — The npm-lock dependency kind, farm side

The farm lays each tarball under npm-lock's directory at the path npm's cache reads it from by digest alone:
`_cacache/content-v2/sha512/<hex 0-2>/<hex 2-4>/<rest of hex>`.
pacote reads a tarball with cacache's by-digest stream whenever the lock gives its integrity and URL
(`npm/pacote` `lib/fetcher.js`), and cacache spells that path from the hex digest (`npm/cacache` `lib/content/path.js`).
npm-lock's layout gives a dependency that one content path as its held files, built from the digest its `Version` carries (D13),
and the content file is its own held marker for `markUsed` and trim.

Each run gets its own npm cache, `<temp>/npm-cache`, whose `_cacache/content-v2` links to the shared content directory;
npm's index, temp and `_npx` writes land in the run's own cache, and the shared content is only read.
A server dependency kind may declare a run-preparation method, a neutral seam beside its other server methods:
it gets the run's temp directory and the kind's directory before the run's first command and returns environment entries.
npm-lock's creates `<temp>/npm-cache/_cacache` with its `content-v2` link and returns `npm_config_cache` set to `<temp>/npm-cache`;
its `settings` returns none, since `settings` gets the cache root alone and no run's temp directory.
npm-lock marks each tarball a run's lock names as used through the `usageMarker` seam, setting its content file's modification time,
so trim evicts the least recently used first; the run's held slots keep trim from running under it.

The farm installs through the hub's `gate.build` (D2): its `npm ci --ignore-scripts` runs in the run's tree,
with the row's `run_settings` and the run's cache, offline, before the type check.
A build-keyed request reuses a kept build tree (`internal/farmserve/runsession.go`), which holds the installed `node_modules`
as the build's output, so a run on a kept tree skips the build and installs nothing;
copying that `node_modules` into the RAM root on each reuse is a stated cost.
The tree a run sends is the commit's tree objects and its changes, so a gitignored `node_modules` never travels.

Bound: install scripts never run on the farm under the documented build, so a package that needs its script to build fails there;
such a hub keeps TypeScript's tier runs local through the tier's `farm: false` or `gate.farm.toolchains`.
The `gate.build` command is the hub's to write, so a build without `--ignore-scripts` runs install scripts on the farm.
esbuild and rollup ship their binaries as platform packages, so vitest's own tree needs no script.
Scripts the hub's own tier commands start, such as `pretest`, run as they do locally.

### D15 — Plans cite TypeScript through quarry v0.6.0

`internal/planglyph/alphabet.go` gains `alphabetCodes`' entry for quarry's `typescript` alphabet,
whose units are file paths and whose self glyph is the file, as quarry's glyph doc describes;
TypeScript has no minted ids and no re-sign, as Python has none.
lym's quarry pin rises from v0.5.0 to v0.6.0, the tag quarry sets on its TypeScript alphabet after its real-checkout round trip;
v0.5.0 to quarry's `548bf08` only adds the TypeScript alphabet constant and the `unit_extension` parse reason,
with no change lym adapts to; that claim covers `548bf08` alone,
and the alphabet part reads the changes from v0.5.0 to v0.6.0 when it bumps the pin.
The pin bump, the row's `plan.glyph_alphabet` and the `alphabetCodes` entry form one part, the first filed once the tag exists,
as the entry says; the parts that need no alphabet need no tag.

### D16 — A TypeScript lens set ships

`internal/lenses/sets/typescript.yaml` (new) is the TypeScript language layer over the neutral lens base,
beside the Go, C# and Python sets, picked by a hub's `lenses.lens_set` as they are.

### D17 — Docs

- `docs/typescript-hub.md` (new) sets up a TypeScript hub as `docs/python-hub.md` does a Python one:
  the scoper, a vitest tier with `counter: vitest`, `results: junit`, `{targets}` and `{args}` and its `dir` at vitest's root,
  the `gate.build` install and type check of D2, whose guard reinstalls only when `package.json` or `package-lock.json` is newer than the last install,
  with `shared_build` on every vitest tier, and its bound that a lock change fails the vitest tiers of a gate call already running
  and can make its red-first check pass falsely;
  that on a hub whose vitest tiers run on the farm, the worktree's `node_modules` comes from red-first's own build in the worktree
  or from a call with `--host local`;
  red-first with its bounds on a file that fails to load and on a vitest root other than the tier's `dir`,
  the farm and its install-script bound, whole calls on a workspaces hub, the lens set, and that no rename tool ships.
- `docs/languages.md` gains the row, the new kinds in its kinds table, the counter concern and D7's adding steps.
- `docs/python-hub.md`'s Red-first section says the check runs `gate.build` in the worktree, before it links, when the root holds no `.venv` (D10).
- `docs/gate-farm.md` covers the node-dist and npm-lock kinds, the per-kind dependency directories,
  the run-preparation seam and the install through the hub's build.

### Added after Discussion (parent, 2026-12-07): Unobserved npm and vitest facts stay unpinned

Decision: Choice B for F1: the four tool facts (npm ci --offline fetching registry metadata, skipping an absent foreign-platform optional tarball, platform fields in real lock entries, vitest JUnit output for a test file that fails to load) stay unpinned until the D11, D13 and D14 tests run. The record states, for each fact, what the design does if it is false. No Node distribution is installed on this machine for the Discussion.

Rationale: Installing Node on the operator's machine is a step outside lym the motif does not need; the later tests observe the facts, and a stated fallback per fact keeps the design sound either way.

### Added after Discussion (arbiter, 2026-12-07): F1: the four npm and vitest facts stay unpinned until the D11, D13 and D14 tests run

Decision: Take review round 1's Choice B. The Discussion does not observe the four facts now; the acceptance tests of D11, D13 and D14 pin them once the parent has arranged the official Node 20+ distribution before the Weave row, as Open risks already says. The fixer states in the record, for each fact, what the design does if the fact proves false, and names the test that pins it: (1) if `npm ci --offline` over a content-only per-run cache fetches registry metadata, the D14 test fails, and npm-lock's farm side keeps TypeScript tier runs local with a cause naming the missing metadata, while D13's hub side, the row and every other decision stand; (2) if `npm ci` fails on a foreign-platform optional entry whose tarball is absent, D13 stops skipping foreign-platform optional entries and the hub sends their tarballs too, at the cost of more tarballs per lock; (3) if real lock entries carry no `os`, `cpu` or `libc` fields (pinned by D13's recorded lock), D13 skips no entry by platform and sends every entry's tarball, the same path as (2); (4) vitest's JUnit record of a test file that fails to load (pinned by D11's recording) is already covered by D10: a failing testsuite or testcase reads red by step 2, and a file vitest records neither way reads unjudged by step 3, the stated bound. Constraints names these four facts in place of its present two, each with its fallback and its pinning test.

Rationale: The record already defers these observations to its acceptance tests and leaves Node's install on this machine to the parent before the Weave row; the board entry runs this as a motif now and calls TypeScript not urgent. Choice A needs a machine-wide Node install that no run agent makes. Each fallback keeps the task inside its goal: a run kept local through a named cause is the record's existing bound pattern (D12, D13, D14), sending more tarballs changes only npm-lock's selection, and the vitest case is D10's stated bound.

## Constraints

- PATTERN-language-table: every new behaviour sits behind a kind a row names, in its concern's one registry,
  with the registry's tier0 coverage test; D3 adds the counter concern under the same rule.
- PATTERN-language-table literals: `.ts`, `package.json` and the row's other file-name facts appear in Go only in
  kind code and registry files; `internal/typescriptimpact` (new) and `internal/importimpact` (new) implement a scope kind
  and join the literal scan's exempt set as the scope kinds' packages do.
- PATTERN-gate-farm: the build's `npm ci` runs offline on the farm, inside the run, from the tree and dependencies the hub sent;
  nothing on the farm fetches from a network.
- PATTERN-lym-files: D6's directories are named only in `internal/lymdirs`.
- PATTERN-sole-parsers: `package-lock.json` gains one parser, in the npm-lock kind; its background lists it.
- PATTERN-config-layers: D3 keeps every existing `counter` and `results` value, so no reinterpretation or move ships;
  the TypeScript hub's own `gate` config is the operator's or that hub's orch's to write, never this run's.
- PATTERN-test-stand-ins: vitest JUnit files and `package-lock.json` fixtures are recordings from real vitest and npm,
  named with their tool versions in a sources file, as `internal/gatecli/testdata/junit/sources.txt` does.
- The farm machine shares the hub's architecture, since the toolchain sent from the hub runs there
  (`internal/farmlisten/uvlock.go`'s machine rule).
- npm facts no doc settles are pinned by D14's real-npm acceptance test:
  `npm ci --offline` fetches no registry metadata when every entry has its URL and integrity,
  it skips a foreign platform's optional entry whose tarball is absent,
  and it writes `node_modules/.package-lock.json`, which D2's install guard reads.

## Auto-mode assumptions

- npm with vitest is the one supported setup (D1).
- Type checking uses the existing `gate.build` step rather than a new gate extras kind (D2).
- The closure is shared (D8) rather than written again for TypeScript.
- Red-first judges TypeScript per file, not per test (D10).
- The documented build installs with scripts off, on the farm as locally (D2, D14).

## Open risks

- Node and npm are not installed on this machine (`node --version`: command not found).
  The acceptance tests that run real npm and vitest, and the recordings of D11 and D13, need Node 20 or later and npm here;
  the parent arranges an official Node distribution on the machine before the Weave row.
- quarry has not tagged v0.6.0 yet (tags end at v0.5.0); D15's part waits on it.
- `pyt-septim-farm-trial` decides whether Python counts as fully supported;
  run after D6 lands, it trials D6's changed Python farm path, so the parent orders the trial and this task's farm parts.

## Acceptance criteria

- D1, D2: the shipped table parses with the `typescript` row, and every registry's tier0 coverage test passes with
  the new kinds `typescript-test-files`, `typescript-checkout`, `vitest`, `node-dist` and `npm-lock`.
- D3: one tier0 test in `internal/gateslot` drives tier validation through each declared counter kind,
  a matching and a mismatched `results`, and `test_cache` on a kind other than `go-json`, reading the rules from the declarations.
- D3: a farm test sends the run of a `vitest` tier whose command is a stand-in script, needing no Node,
  that copies a recorded vitest JUnit file to the path its `--outputFile.junit=` word names,
  and reads its counts back over the wire's results format field.
- D3, D11: the vitest counter reads recorded vitest JUnit files of a passing run, a failing run and a run with a file
  that fails to load, reports their counts and failures, and refuses a call's own `--outputFile` word; tier0.
- D4: a tier0 planparser test seeds a `none`-kind plan on the `typescript` row from a card's paths,
  and a `none`-kind plan on the `dotnet` and `python` rows with the seeds those rows get today.
- D5: the tier0 alphabet scan fails on a fixture reference to quarry's C# alphabet constant outside the exempt files,
  and passes on the repository.
- D6: a farm test runs a Python dependency send with uv-lock's settings pointing at its per-kind directory.
- D8: `internal/pythonimpact`'s existing tests pass unchanged on the shared core.
- D9: one broad test over a TypeScript fixture tree derives the test files a change reaches through relative imports,
  `.js` endings onto `.ts` and `.tsx`, `index` files, dynamic imports, `require` and a `paths` alias through `extends`,
  and Whole for a changed runner config, a changed `package.json`, a `workspaces` root
  and a nested `tsconfig.json` below the tier dir that declares a `paths` alias; tier0 or tier1.
- D10: one test runs `typescript-checkout` with the tier run replaced, reading recorded JUnit files from a tier whose `dir`
  is not the worktree root, among them D11's recording of a file that fails to load,
  and reports failed, red, unjudged and green, and the root cause on an unjudged run whose classnames match no selected file;
  the existing `python-checkout` test passes on the shared helper,
  and a Python red-first run with a `shared_build` tier runs no build in the checkout.
- D10: a `typescript-checkout` run whose worktree root holds no `node_modules`, as a fresh worktree of a farm hub has,
  runs a stand-in `gate.build` on this machine that makes one in the worktree and links it,
  fails with the build's failure when the build fails, and fails with the missing-`node_modules` cause when the build makes none;
  a `python-checkout` run on a worktree with no root `.venv` runs the build in the worktree and links the `.venv` it made.
- D12: a farm test provisions a node-dist toolchain from a distribution laid out as the official tarball,
  sends only its kept files, and keeps the run local for a root without npm's package and for a root of `/usr`.
- D13: a tier0 test parses a recorded `package-lock.json` of a vitest project with a workspace,
  selects the farm platform's esbuild and rollup entries and a workspace's nested dependency under `packages/<name>/node_modules/`,
  skips link, workspace and other-platform entries,
  and gives a local cause for a git source and for lock version 1.
- D14: an integration test with real Node and npm builds a lock over local tarballs it packs,
  lays them through the npm-lock server kind into a shared content directory it makes read-only,
  and runs the documented build's `npm ci --ignore-scripts` with the row's run settings, no network
  and the per-run cache the run-preparation seam makes;
  `npm ci` succeeds and installs every package, skipping the lock's foreign-platform optional entry,
  and writes `node_modules/.package-lock.json` no older than `package.json` and the lock;
  the documented build run again over the same lock leaves `node_modules` in place.
- D15: `alphabetCodes`' coverage test passes with the `typescript` row's alphabet,
  a glyph chain test over a TypeScript fixture resolves a class member and a file self glyph through quarry,
  and D4's planparser test seeds a `none`-kind plan on the `typescript` row from a glyph target's file.
- D16: a tier0 lenses test loads `lens_set: typescript` over the neutral base.
- Review: D7 — the plan overview block, the darn write template, the darn recipe comment, `loomshed.NewRedFirstGate`'s comment
  and `internal/gateslot/template.yaml` name no fixed language list and no stale red-first claim.
- Review: D17 — `docs/typescript-hub.md` (new) holds a working hub config for the scoper, a vitest tier, D2's guarded `gate.build`
  install and type check with its lock-change bound, red-first with its bounds, the farm with its install-script bound,
  and where a farm hub's worktree gets its `node_modules`;
  `docs/languages.md` lists the row, every new kind and the counter concern, and its "Adding a language" lists every step;
  `docs/gate-farm.md` describes node-dist, npm-lock, the per-kind dependency directories,
  the run-preparation seam and the install through the hub's build.

## PATTERN changes

- `PATTERN-language-table` — changes: Choosing behaviour by a hub's language: only `langtable`'s rows, from its one shipped file; code only behind a kind a row names, one registry per concern, each covering every kind its concern declares; no row's file-name literal or named glyph alphabet elsewhere.

## Notes for the plan writer

- The background of `PATTERN-language-table` gains the counter registry `counterKinds` in `internal/gatecli`,
  the alphabet scan of D5, and the import-closure packages in the literal scan's exempt set.
- The background of `PATTERN-sole-parsers` gains the `package-lock.json` parser.
- Rough size, from the Python parts' figures: D3 to D8 are refactors of a few hundred lines each, D8 the largest;
  the TypeScript reader is about the size of Python's lexer and closure, some 500 lines;
  node-dist is under 150 lines across both ends; npm-lock is the largest kind, near uv-lock's 850 hub lines
  less its marker evaluation, so some 400 hub lines and 150 server lines.
