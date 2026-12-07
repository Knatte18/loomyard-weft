## Goal

The npm-lock dependency kind, hub and farm side, with the run-preparation seam

Takes: lymdirs' per-kind dependency roots from counter-kind-registry; the typescript row and its run_settings from typescript-scope-row. Node 20 or later and npm on this machine for the recorded lock and the real-npm test (first Open risk). If a pinned npm fact proves false, the record's added F1 decision states the fallback: npm-lock's farm side keeps runs local with a cause naming the missing metadata, or D13 sends foreign-platform optional tarballs too.
Delivers: D13 whole: npm-lock's hub side in farmlisten reading package-lock.json version 2 or 3 through its packages map at any node_modules/ depth, skipping the root, workspace, link and inBundle entries and entries whose os, cpu or libc exclude the farm, requiring an https resolved URL and a sha512 integrity, local causes for an absent or version 1 lock, a non-registry source, no sha512, and a 401 or 403 fetch; the farmwire function folding version and hex digest into Version; fetching into npm-lock's fetch directory with its sha512 check; recorded lock cuts named in a sources file. D14 whole: npm-lock's server side in farmserve laying each tarball at _cacache/content-v2/sha512/<hex 0-2>/<hex 2-4>/<rest>, the content file as held marker for markUsed and trim, the run-preparation method on server dependency kinds creating <temp>/npm-cache/_cacache with its content-v2 link and returning npm_config_cache, empty settings, the usageMarker marking; the kind declared in langtable and the typescript row's farm dependencies set to npm-lock. PATTERN-sole-parsers' background lists the package-lock.json parser.
Exports: npm-lock's hub and server kinds, called through farmlisten's hubDependencyKinds and farmserve's serverDependencyKinds registries in this part; the run-preparation method, called by farmserve's run setup in runsession.go in this part; the farmwire npm version fold, called by farmlisten's npm-lock fetch and farmserve's npm-lock layout in this part.

## Scope

The part changes these packages:

- internal/farmlisten (about 820 changed lines)
- internal/farmwire (about 45 changed lines)
- internal/langtable (about 35 changed lines)
- internal/farmserve (about 870 changed lines)
- internal/gatecli (about 30 changed lines)
- pattern (about 5 changed lines)

## Decisions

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class scope, severity BLOCKING, open in rounds 1)
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - lock-test-pins-rolldown-not-esbuild-rollup (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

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

## Rulings

<!-- lym:ruling arbiter-r1-d59a08 -->
- Ruled by arbiter on 2026-12-07, on finding F2, at round 1 at Code-Bouncer of run npm-lock-dependency-kind: Accept the substitution: D13's tier0 criterion is met by the recording's farm-platform @rolldown/binding-linux-* and lightningcss-linux-* entries, which vitest 5.1.2 reaches in place of esbuild and rollup and which test the same selection rule; no re-recording.
<!-- /lym:ruling arbiter-r1-d59a08 -->

<!-- lym:ruling parent-54cd69 -->
- Ruled by parent on 2026-12-07, on finding F2: Option (a): accept the rolldown and lightningcss platform entries in place of esbuild and rollup; vitest 5.1.2 reaches its platform binaries through them and they test the same selection rule
<!-- /lym:ruling parent-54cd69 -->
