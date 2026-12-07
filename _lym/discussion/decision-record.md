## Goal

The test counter becomes a declared concern, with the vitest counter, and farm dependency dirs belong to their kind

Takes: The record as it stands. The vitest JUnit recordings of D11, which this part's D3 farm test and D10's later test read, need Node 20 or later and vitest on this machine, the first Open risk that npm-lock-dependency-kind carries; the parent arranges the official Node distribution before this part's Weave row. D6 runs before pyt-septim-farm-trial, which trials D6's changed Python farm path, as the third Open risk says.
Delivers: D3 whole: counter kinds go-json, vstest, pytest and vitest declared in internal/langtable with results format, test-cache and farm-placement facts; gateslot tier validation from the declarations; the gatecli counterKinds registry replacing newCounter's switch, conflictingResultsWord, the pytest --junit-xml= word for every JUnit tier, the pytestCounter assertions and counterVSTest comparisons; farmwire's JUnitResults boolean replaced by the results format by name with ProtocolVersion raised by one; farmcore.RunFacts carrying the declared facts. D11 whole: the vitest counter kind with its --reporter=default --reporter=junit --outputFile.junit= word, --passWithNoTests on narrowed invocations only, counting through junit.go, and recorded vitest JUnit files named in testdata/junit/sources.txt. D6 whole: one farm dependency root and one hub fetch root in lymdirs with per-kind subdirectories, uv-lock's settings setting UV_FIND_LINKS in place of the python row's run_settings, neutral names for the farm wheel dir, DependencySource.Cache and the held-wheels trim item, removal of the old pythonwheels and wheels dirs.
Exports: langtable counter-kind declarations, read by gateslot's tier validation and by gatecli's counterKinds in this part; gatecli counterKinds, called by tierrun.go, farmattempt.go, trx.go and invocationresults.go in this part; the farmwire run message's results format field, set by gatecli farmattempt.go and read by farmserve runner.go and runsession.go in this part; farmcore.RunFacts declared facts, set by gatecli farmroute.go and read by RunBar in this part; lymdirs' farm dependency root and hub fetch root, read by farmserve's uv-lock kind and gatecli's farm fetch in this part; uv-lock's UV_FIND_LINKS settings, called by farmserve language.go's settings builder in this part.

## Scope

The part changes these packages:

- internal/langtable (about 135 changed lines)
- internal/gateslot (about 80 changed lines)
- internal/gatecli (about 730 changed lines)
- internal/farmcore (about 55 changed lines)
- internal/farmwire (about 25 changed lines)
- internal/farmserve (about 210 changed lines)
- internal/farmlisten (about 25 changed lines)
- internal/lymdirs (about 15 changed lines)

## Decisions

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

- `pyt-septim-farm-trial` decides whether Python counts as fully supported;
  run after D6 lands, it trials D6's changed Python farm path, so the parent orders the trial and this task's farm parts.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farmdoc-omits-vitest (class consistency, severity MEDIUM, open in rounds 1)
  - languages-kinds-table-lacks-counter (class consistency, severity MEDIUM, open in rounds 1)
  - loadconfig-decode-rows-removed (class consistency, severity MEDIUM, open in rounds 1)
  - narrowed-share-marking-unpinned (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D3: one tier0 test in `internal/gateslot` drives tier validation through each declared counter kind,
  a matching and a mismatched `results`, and `test_cache` on a kind other than `go-json`, reading the rules from the declarations.
- D3: a farm test sends the run of a `vitest` tier whose command is a stand-in script, needing no Node,
  that copies a recorded vitest JUnit file to the path its `--outputFile.junit=` word names,
  and reads its counts back over the wire's results format field.
- D3, D11: the vitest counter reads recorded vitest JUnit files of a passing run, a failing run and a run with a file
  that fails to load, reports their counts and failures, and refuses a call's own `--outputFile` word; tier0.
- D6: a farm test runs a Python dependency send with uv-lock's settings pointing at its per-kind directory.
