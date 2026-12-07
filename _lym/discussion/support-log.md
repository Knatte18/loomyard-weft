# Support log — TypeScript support in lym through the language table

## Interview

The session ran autonomously with no advisors; every pick below is an auto-pick, listed in the question ledger.

### Turn 1 — the task and the board

The entry asks which of TypeScript's kinds lym has and which are new,
and the operator's 2026-12-07 decisions make every place needing code beyond new kinds and a row a table defect to fix.
The board holds no `Decision for typescript-support:` note.
Touching entries: the `python` project (the model), `pyt-septim-farm-trial` (waits on the farm; D6 moves its wheel directories),
and `python-rename-tool-runnable` (rename tools; no overlap, since D17 ships no TypeScript rename tool).
The recipe is motif, so the record becomes a Sketch and raddle files its parts later.

### Turn 2 — exploration by five subagents

- Python gate and plan audit: the counter set is a hard-coded switch in `internal/gateslot` and `internal/gatecli`,
  with the pytest `--junit-xml=` flag applied to every JUnit tier and `*pytestCounter` assertions in the farm path;
  card seeds use per-language flags and seed types; `alphabetCodes` needs a TypeScript entry by design.
- Python farm audit: no language-name switch in the farm packages, but Python-named directories in `internal/lymdirs`,
  a YAML `run_settings` value spelling the Go constant's path, and wheel-named shared code in the gate and trim.
- Non-Go content: lens sets picked by `lenses.lens_set`; `language.rename_tools` is hub config;
  stale language lists in the plan overview block, the darn red-first prose and the gateslot template;
  C#-only branches in `internal/planparser/validate.go`, `internal/planparser/glyphref.go` and `internal/batcher/boundary.go`.
- quarry: alphabet `typescript`, extensions `.ts`, `.tsx`, `.mts`, `.cts`, units are file paths,
  v0.5.0..`548bf08` additive only, no v0.6.0 tag yet.
- Ecosystem: the one local JavaScript project uses npm; Node is not installed here;
  vitest has a built-in JUnit reporter, jest needs `jest-junit`; npm lock v3 holds `resolved` and `integrity`.

### Turn 3 — checks done in this session

- Read `internal/langtable/languages.yaml`, `docs/languages.md` and the kind lists in `internal/langtable/langtable.go`.
- Confirmed the counter switch and pairing rules in `internal/gateslot/tiers.go`, `newCounter` in `internal/gatecli/counters.go`
  and the `junitXMLArg` use in `internal/gatecli/farmattempt.go`.
- Confirmed `goExtrasByKind` is a Go-or-nothing boolean, so a type-check extras kind would need that registry reshaped;
  the hub's `gate.build` step with `shared_build` already runs a command once per call locally and on the farm, so D2 uses it.
- Confirmed the farm machine shares the hub's architecture (`internal/farmlisten/uvlock.go`) and that the wire has a protocol version.
- A web-fetch agent read pacote `lib/fetcher.js` (by-digest cache read gated on integrity and resolved, not on offline),
  cacache `lib/content/path.js` (hex digest, two two-character segments), vitest.dev v5.1.2 reporters and CLI pages
  (`--outputFile.junit`, classname is the relative file path, name is the full title),
  and npm v10's package-lock page (fields listed; `os`, `cpu` and `libc` not listed there).
  Two facts stayed unconfirmed by docs: whether `npm ci --offline` fetches registry metadata, and vitest's exit code on a filter miss.
  The first is pinned by D14's real-npm test.
  D11 passes `--passWithNoTests` on narrowed invocations so they do not rest on the second,
  and red-first judges from the JUnit file alone, failing a run that leaves none.

### Turn 4 — lens review

Six forks ran, and every one returned a report. Each finding is listed below with its lens and the outcome:

- leanness 1 (D1 rationale comparison): fixed, trimmed to one clause.
- leanness 2 (D3 history rationale): fixed, cut.
- leanness 3 (D9 Whole list repeats D8's non-source rule): fixed. D8 names the rule, and D9 keeps only the reader's own cases.
- leanness 4 (tool facts stated twice): fixed. The sources stay in the decisions, and Constraints keeps only the two facts pinned by test.
- leanness 5 (tolerant-records bullet): fixed, cut.
- leanness 6 and board-scope 3 (the T3 risk line): fixed, rewritten to say the trial exercises D6's path, for the parent to order.
- leanness 7 (quarry tag stated twice): fixed. The Open risks line is now one clause.
- leanness 8 (excalidraw note): fixed, cut.
- leanness 9 (D2 type-check reasoning): fixed, trimmed to one clause.
- leanness 10 (D16 test claim): fixed. The criterion now states a test's intent.
- board-scope 1 (no sizing): fixed. A sizing note was added to Notes for the plan writer.
- board-scope 2 (pin-bump order): fixed. D15 makes the alphabet part the first one filed once the tag exists.
- existing-paths 1 and walkthrough 5 (a `{dependencies}` placeholder beside the kinds' `settings`): fixed. The placeholder is dropped, and each kind's `settings` points a run at its directory.
- existing-paths 2 (trim under a running install): fixed. npm-lock marks its tarballs in use through `usageMarker`.
- existing-paths 3, interactions 8 and walkthrough 2 (writes to the shared cache): fixed. Each run gets its own cache, linked to the shared content, and the D14 test makes that content read-only.
- existing-paths 4 and walkthrough 8 (Python's own path drops): fixed. D8 keeps `.pyc` and `pyvenv.cfg` in Python's reader.
- existing-paths 5 (whether `node_modules` travels): rejected as a design gap. `docs/gate-farm.md` says a run sends the commit's tree objects and its changes, so ignored paths never travel; D14 now states this.
- bound-breaker 1 (system and distro Node roots): fixed. D12 requires the tarball layout, refuses `/usr` and `/usr/local`, and sends only the kept files.
- bound-breaker 2 and interactions 2 (exit-code red rule): fixed. D10 judges in order from the JUnit file, with no exit-code red, and drops test files the head no longer holds.
- bound-breaker 3 (`.js` onto `.tsx`): fixed in D9.
- bound-breaker 4 and interactions 1 (workspaces): fixed. D13 reads only `node_modules/` keys, and D1, D9 and D17 state the whole-run bound.
- bound-breaker 5 (a `none` plan on a Go hub): fixed. D4 says a kind with no seeder seeds nothing.
- bound-breaker 6 (old wheel directory): fixed. The farm server removes it at start.
- bound-breaker 7 (npm architecture names): fixed. D13 names the mapping.
- interactions 3 and walkthrough 4 (JUnit path base): fixed. D10 joins classnames to the tier's `dir`, which must be vitest's root, and D17 documents it.
- interactions 4 (`ParseMintedCSharpID` versus the scan): fixed. It moves into the csharp kind's code.
- interactions 5 and walkthrough 6 (D4's test needs the alphabet): fixed. The glyph half moves to D15's criterion.
- interactions 6 (shared build in red-first): fixed. D10 runs no shared build when `red_first_shared_build` is false.
- interactions 7 (conflicting call words): fixed. The check is part of the D3 registry entry.
- interactions 9 (`ignore_scripts` for every command): fixed. It moves to the install step's own flag.
- interactions 10 (wire bump per part): fixed. Each part that changes a wire message raises the version.
- walkthrough 1 (install before the shared build; kept trees): fixed in D14.
- walkthrough 3 (inherited `paths`): fixed. D9 resolves `paths` through relative `extends`, and goes Whole for a package `extends`.
- walkthrough 7 (the hint matches several rows): fixed. The hint names every row that parses the entry.

## Rejected alternatives

- **pnpm as the first lock kind**: built for offline installs, but needs a second toolchain payload; no local project uses it.
- **jest or node:test as the runner**: jest needs `jest-junit` and a TypeScript transform; node:test needs a type-stripping Node.
- **A `tsc` gate extras kind**: the extras registry is a Go-or-nothing boolean, and `gate.build` already runs a hub command
  once per call on both ends.
- **A tier command that chains `tsc` before vitest**: a type error leaves no JUnit file, read as an unread run, and red-first breaks.
- **A per-test red-first for TypeScript**: needs a lexer for `it`/`test` call bodies and title strings; fragile for small gain.
- **Shipping the hub's `node_modules`**: bulky, couples hub and farm layouts, and skips the lock's integrity.
- **Running `npm cache add` on the farm per tarball**: spends the toolchain at dependency arrival; the by-digest path needs none.
- **Writing a TypeScript scope kind from scratch**: duplicates `pythonimpact`'s closure and fallbacks; D8 shares them.
- **A `{dependencies}` run-settings placeholder**: a second route beside each dependency kind's `settings`, which can drift.
- **One npm cache shared and written by every farm run**: concurrent runs would share mutable state; each run gets its own.
- **Red when vitest exits non-zero**: turns a missing `node_modules` or a deleted test file into a passing red-first gate.
- **`whole` scope for TypeScript**: simplest, but leaves TypeScript below Python's parity on narrowed calls.
- **Renaming the `pytest` counter to `junit`**: needs a config reinterpretation, and exit judgement still differs by runner.
- **Tying the lens set to the row**: couples the lenses module to gate config; the operator picks a set as for other languages.
- **A `node` guard like `shuttle.deny_python`**: no evidence agents edit files through node scripts.

## Review rounds

### Round 1

The review raised one decision for the parent (F1, unobserved npm and vitest facts) and twenty design and consistency findings.
The fixer made these choices:

- F2: `gate.build` is `npm ci --ignore-scripts && npx tsc --noEmit`, and the farm installs through it, so D14 drops its install step.
- F3: an npm dependency folds its sha512 hex into `Version`; the wire's shape is unchanged.
- F8: a test-side directory comes from the import reader, not `dir_suffixes`, since a `dir_suffixes` entry makes every source file there a test file.
- F11: narrowed vitest invocations pass `--passWithNoTests`; whole and red-first ones do not.
- F13: a web-fetch agent read the TypeScript modules reference, vite.dev v8.4.1, vitest.dev v5.1.2 and `nodejs/node`'s
  install script and Makefile (https://github.com/nodejs/node/blob/main/tools/install.py and the Makefile beside it). The handbook lists no `.jsx` onto `.tsx` substitution, so D9 drops it.
  Vite reads tsconfig `paths` only under `resolve.tsconfigPaths`.
  vitest's docs do not settle its JUnit recording of a file that fails to load, so D10 states that bound.
- F14: D12 states the self-contained-binary bound rather than reading the ELF dynamic section.

### Round 2

- F1 (a farm hub's worktree never gets `node_modules`): of the review's two choices, red-first runs `gate.build` in the worktree when its linked directory is missing,
  for `node_modules` and Python's root `.venv` alike, rather than naming a `--host local` call as the way forward.
  A way forward that each fresh worktree of a farm hub must take by hand before its first red-first check is friction the check can remove itself;
  D2 and D17 still name `--host local` as the other route.
- F2 (`npm ci` deletes `node_modules` under a concurrent call): D2's build reinstalls only when `package.json` or `package-lock.json`
  is newer than npm's hidden lock, `node_modules/.package-lock.json`; D14's real-npm test pins that npm writes it,
  and the lock-change race stays a stated bound.
  The self-check added `package.json` to the guard, so a `package.json` out of step with the lock fails on this machine as on the farm.

## Question ledger

- Q1 (auto-pick): which package manager and runner? npm with vitest (D1).
- Q2 (auto-pick): how is TypeScript type checked? The hub's `gate.build` step with `shared_build` (D2).
- Q3 (auto-pick): which plan kind? `none`, with D4's neutral path seeding, since units are file paths.
- Q4 (auto-pick): fix the counter set as a declared concern? Yes, keeping every existing value (D3).
- Q5 (auto-pick): share the import closure? Yes, `internal/importimpact` (D8).
- Q6 (auto-pick): red-first granularity? Per file, judged from the JUnit file alone (D10).
- Q7 (auto-pick): install scripts on the farm? Off for the install step; a hub needing them keeps its runs local (D14).
- Q12 (auto-pick): resolve tsconfig `paths` aliases or run Whole? Resolve them through relative `extends` (D9).
- Q8 (auto-pick): move the Python wheel directories? Yes, with a one-time re-fetch (D6).
- Q9 (auto-pick): JavaScript sources? Out, since quarry's alphabet does not parse them.
- Q10 (open, parent): Node and npm are absent on this machine; the real-tool tests need them (Open risks).
- Q11 (open, parent): quarry v0.6.0 is not tagged; only D15's alphabet work waits on it.
