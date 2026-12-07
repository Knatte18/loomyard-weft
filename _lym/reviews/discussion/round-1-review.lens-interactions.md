```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, run over the decision record's pairs of decisions and checked against its acceptance criteria and constraints.

**Pairs checked**
- D2 (type check through `gate.build`, `shared_build`) × D10 (no shared build in red-first when `red_first_shared_build` is false): held. `tsc` never judges the base.
- D2 × D10 × D14 (where `node_modules` comes from: the local worktree, the red-first link, the farm install step): broken, finding 1.
- D3 (counter registry, results word) × D11 (vitest word): held, provided the entry renders both the local word and the farm `"$JUNIT_FILE"` word.
- D3 × D10 (tier selection: python by `results junit`, TypeScript by `counter vitest`, through one shared helper): held.
- D3 (`test_cache` only on `go-json`) × D11: held.
- D3 (protocol bump per wire-shape part) × D13/D14 (new dependency on the wire): broken, folded into finding 3.
- D3 acceptance criterion (farm test of a vitest JUnit tier) × D12–D14 (node toolchain and npm deps on the farm): broken as ordering, finding 4.
- D4 (`none`-kind path seeding) × D15 (alphabet waits on the v0.6.0 tag) × D1/D2 criterion: held. The path half is tested in D4 and the glyph half in D15.
- D2 (`glyph_alphabet: typescript`) × D15 (alphabet part filed once the tag exists) × `alphabetCodes` coverage: held. D15 orders it.
- D5 (scan of alphabet constants) × D15 (new `glyph.TypeScript` in `alphabet.go`): held, since that file is exempt.
- D5 (row-read hint) × D2 (TypeScript row): held.
- D6 (per-kind dirs, `settings` seam) × D14 (per-run npm cache linked to shared content): broken, finding 2.
- D6 (generic held trim item) × D14 (`usageMarker` for tarballs): broken, folded into finding 3.
- D6 (old `pythonwheels` removal) × D13/D14: held.
- D6 × D2 (python `run_settings` lose `UV_FIND_LINKS`; TypeScript `run_settings` set npm logs only): held.
- D8 (shared core, non-source change → Whole) × D9 (Whole triggers) × D9 criterion (changed `package.json` → Whole): held.
- D8 × D4 (one seed shape into the shared closure): held.
- D9 (tier dir's `tsconfig.json`) × D10 (tier `dir` must be vitest's root): held.
- D9 (workspaces → whole) × D1 × D13 (`node_modules/` keys only): held.
- D10 judgement × D11 (no readable JUnit file fails, load-failure recording): held as stated. Whether the record defers the fact is the handler's call.
- D10 (local checkout) × farm placement (`Checkout` bar keeps red-first local): held.
- D12 (sent distribution) × D14 (install step runs npm with the run's toolchain): held as far as the record states.
- D13 (skips foreign-platform entries) × D14 (`npm ci` skips them with the tarball absent) × Constraints test pin: held as consistent.
- D14 install step × kept tree × D2 offline `run_settings`: held.
- D7 × D10 (prose about the `none` kind passing unjudged): held.
- Constraint PATTERN-language-table literals × D9/D12/D13 kind code: held.
- Constraint offline farm × D14 × D2 `npm_config_offline`: held.
- Acceptance criteria D10, D11 and D14 × their decisions: held.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D2/D10/D14
   - **Summary:** no decision makes the worktree's `node_modules`, which the local vitest tiers and D10's red-first link need. The one obvious way, `npm ci` in `gate.build`, would then run on the farm as the shared build after D14's install step, with install scripts on, which breaks D14's bound that scripts never run on the farm.
   - **Evidence:** `decision-record.md:65` (`gate.build` is `npx tsc --noEmit`), `:186` (worktree `node_modules` linked in), `:253-258` (install step before the shared build; scripts never run on the farm). Compare `docs/python-hub.md:42`, where Python's `gate.build` makes `.venv`.
   - **Fix:** decide how a TypeScript worktree gets `node_modules` locally, and how that step coexists with D14's farm install step and its script bound.

2. MEDIUM · design · `_lym/discussion/decision-record.md` D6/D14
   - **Summary:** D14 has npm-lock's `settings` give each run its own `npm_config_cache` in `{temp}`, with `_cacache/content-v2` linked to the shared content. The server dependency `settings` seam that D6 builds on takes only the cache root and returns environment entries, so it can neither name the run's temp dir nor create the link. No decision says who makes the link, or when, before the install step.
   - **Evidence:** `internal/farmserve/dotnet.go:91` `settings(root string)`, `internal/farmserve/python.go:67`, `decision-record.md:122`, `:246-248`.
   - **Fix:** state which seam makes the per-run cache and its link before the install step, and with what inputs.

3. MEDIUM · design · `_lym/discussion/decision-record.md` D13/D14
   - **Summary:** D14 lays each tarball at a path built from its sha512 digest and marks use through `usageMarker`. Both ends find a dependency's files only through `DependencyLayout.heldFiles(dep)`, and `farmwire.Dependency` carries only `Name` and `Version`. `uvLockDependencies.markUsed` also touches held markers only.
   - **Missing decisions:**
     - how an npm dependency carries its digest on the wire, for example `Version` folding the hex as `WheelVersion` folds a CPython tag;
     - whether that changes a wire message's shape, so that D3's protocol-bump rule applies;
     - what npm-lock's held marker is, so that marking and trim work.
   - **Evidence:** `internal/farmwire/dependency.go:33-42`, `:58-60`, `internal/farmserve/python.go:120-125`, `decision-record.md:236`, `:242-250`.

4. LOW · consistency · `_lym/discussion/decision-record.md` Acceptance criteria D3
   - **Summary:** the D3 farm test "sends a vitest JUnit tier's run". A real vitest run on the farm needs D12's node-dist toolchain and D13/D14's npm dependencies, so D3, a refactor part, either waits on those parts or stands in a command that writes a recorded JUnit file. The criterion does not say which.
   - **Evidence:** `decision-record.md:332`, against `:216-261`.
   - **Fix:** name a recorded-JUnit stand-in command, or place the test with D12–D14.

Tool calls: none. Throwaway repositories created: none.
