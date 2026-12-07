## Goal

The import closure is shared in importimpact, and the node-dist toolchain kind

Takes: counter-kind-registry's counterKinds and lymdirs roots; glyph-alphabet-neutral's PATTERN-language-table text.
Delivers: D8 whole: internal/importimpact (new) with the diff derivation, the drop of the row's tool_paths and inert paths, the closure from changed or seeded files, test file selection by the row's plan.test_files, the Whole fallbacks and the scan's skipped directories; the import reader interface with specifiers, resolution, forced Whole, select-all-below files and the test-side rule; internal/pythonimpact keeps Python's reader, its .pyc and pyvenv.cfg drops and ChangedTests, with python-checkout's test-side check reading the Python reader's rule; importimpact in the literal scan's exempt set; PATTERN-language-table's background gains counterKinds and the import-closure packages. D12 whole: the node-dist toolchain kind declared in langtable, its hub side in farmlisten (node --version, distribution root two levels above node, the official tarball layout check, local causes for /usr, /usr/local, a missing layout or a version manager's shim, sending bin/node, bin/npm, bin/npx and lib/node_modules/npm with their symlinks) and its server side in farmserve located by program_path and version_pattern. No row names node-dist until typescript-scope-row.
Exports: importimpact's derivation and Reader, called by pythonimpact in this part and by typescriptimpact in typescript-scope-row; the reader's test-side rule, called by gatecli redfirstpython.go in this part; node-dist's hub and server kinds, called through farmlisten's hubToolchains and farmserve's serverToolchains registries in this part.

## Scope

The part changes these packages:

- internal/importimpact (about 800 changed lines)
- internal/pythonimpact (about 100 changed lines)
- internal/gatecli (about 15 changed lines)
- internal/langtable (about 25 changed lines)
- internal/farmlisten (about 250 changed lines)
- internal/farmserve (about 170 changed lines)
- pattern (about 10 changed lines)

## Decisions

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - importimpact-missing-from-literal-scan-exempt-set (class decision, severity MEDIUM, open in rounds 1)
  - node-dist-dependency-program-not-npm (class design, severity MEDIUM, open in rounds 1)
  - node-dist-resolved-npm-npx-cannot-load (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D8: `internal/pythonimpact`'s existing tests pass unchanged on the shared core.
- D12: a farm test provisions a node-dist toolchain from a distribution laid out as the official tarball,
  sends only its kept files, and keeps the run local for a root without npm's package and for a root of `/usr`.

## Rulings

<!-- lym:ruling arbiter-r1-2745ef -->
- Ruled by arbiter on 2026-12-07, on finding F1, at round 1 at Code-Bouncer of run import-closure-node-dist: Accept the gap. bin/npm and bin/npx travel resolved as D12 asks, and they are made to run on the farm in npm-lock-dependency-kind, the first part that runs npm there.
  Follow-up work outside the run, filed as the board note import-closure-n-followup-2745ef (Make node-dist's bin/npm and bin/npx run on the farm).
<!-- /lym:ruling arbiter-r1-2745ef -->

<!-- lym:ruling arbiter-r1-0f66c8 -->
- Ruled by arbiter on 2026-12-07, on finding F3, at round 1 at Code-Bouncer of run import-closure-node-dist: Accept the omission. importimpact holds no row literal, and the exempt list's stale check would fail on an entry that matches nothing, so the package does not join the exempt set.
<!-- /lym:ruling arbiter-r1-0f66c8 -->
