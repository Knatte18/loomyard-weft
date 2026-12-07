## Goal

Language-neutral card seeds, the typescript-test-files scope kind and the typescript row

Takes: importimpact's derivation and Reader from import-closure-node-dist; the node-dist kind; the vitest counter. D4's criterion seeds on the typescript row, so this part also writes the row of D1 and D2's values but three, which typescript-red-first-docs, npm-lock-dependency-kind and quarry-typescript-alphabet set: red_first stays none until typescript-red-first-docs sets typescript-checkout, farm dependencies stay none until npm-lock-dependency-kind sets npm-lock, and plan.glyph_alphabet stays unset until quarry-typescript-alphabet adds it (D15). typescript-red-first-docs lists D1 and D2 and carries their criterion once the row is whole.
Delivers: D4 whole: a plan kind's registry entry may supply a seeder; seedsCSharp and seedsPython go, the csharp and python entries keep their mapping as their seeder; a none-kind plan seeds through the hub row's plan kind or by path; deriveDotnetScope and derivePythonScope read the one seed shape. D9 whole: internal/typescriptimpact (new) reading import, export-from, side-effect import, literal import() and require() specifiers with comments and other strings dropped, bundler resolution with extension substitution and index files, compilerOptions.paths through baseUrl and the extends chain, bare specifiers as packages, test files by the row's suffixes, and the Whole cases for runner configs, a package-extending or nested paths/baseUrl tsconfig, and a root package.json with imports or workspaces; the test-side rule for test, tests and __tests__ directories; the typescript-test-files scope kind in langtable and gatecli's scope registry; typescriptimpact in the literal scan's exempt set. D1 and D2 in part: the typescript row in languages.yaml with its files, gate (scope typescript-test-files, own_as_diff, card_as_diff, test_unit, red_first_shared_build false, build_cache none, extras none), plan (kind none, formatter none, test_files) and farm (toolchain node-dist, programs, version_pattern, program_path, run_settings) values.
Exports: typescriptimpact's reader, called by gatecli typescriptscope.go in this part; the plan kind seeder field, called by gatecli scopekind.go's scope derivation in this part; the typescript row, read by langtable's table load and every registry's coverage test in this part.

## Scope

The part changes these packages:

- internal/typescriptimpact (about 1300 changed lines)
- internal/gatecli (about 255 changed lines)
- internal/planparser (about 115 changed lines)
- internal/langtable (about 90 changed lines)

## Decisions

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
  - F5 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D4: a tier0 planparser test seeds a `none`-kind plan on the `typescript` row from a card's paths,
  and a `none`-kind plan on the `dotnet` and `python` rows with the seeds those rows get today.
- D9: one broad test over a TypeScript fixture tree derives the test files a change reaches through relative imports,
  `.js` endings onto `.ts` and `.tsx`, `index` files, dynamic imports, `require` and a `paths` alias through `extends`,
  and Whole for a changed runner config, a changed `package.json`, a `workspaces` root
  and a nested `tsconfig.json` below the tier dir that declares a `paths` alias; tier0 or tier1.

## Rulings

<!-- lym:ruling arbiter-r1-4d1f28 -->
- Ruled by arbiter on 2026-12-07, on finding F5, at round 1 at Code-Bouncer of run typescript-scope-row: Keep the baseUrl resolution of an unmatched bare specifier in pathMapping.targets, with its doc.go sentence and summary bullet, because it matches the type check's resolution that D9 says the reader follows, and it only adds edges.
<!-- /lym:ruling arbiter-r1-4d1f28 -->
