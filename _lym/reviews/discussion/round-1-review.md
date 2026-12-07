---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:305
    summary: "The npm-lock and vitest designs rest on four tool facts nobody has observed, and the record leaves them to later tests that need Node, which this machine lacks: whether `npm ci --offline` fetches registry metadata, whether it skips an absent foreign-platform optional tarball, whether real lock entries carry `os`/`cpu`/`libc` (the support log says npm's lock docs do not list them), and how vitest's JUnit file records a test file that fails to load."
    fix: "For the run's parent. Choice A: arrange an official Node 20+ distribution on this machine now, so the Discussion fixer runs each experiment and records the command, its output and the npm and vitest versions in Constraints. The experiments are `npm ci --offline` over a cache that holds content-v2 only, a lock with an absent foreign `@esbuild/*` tarball, a real lock of a vitest project showing its platform fields, and the vitest JUnit file for a test whose import fails. D10, D13 and D14 are then rewritten on the observed results. Choice B: accept the four facts as unpinned until the D11, D13 and D14 tests run, with the record stating, for each one, what the design does if the fact is false."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:65
    summary: "No decision makes a task worktree's `node_modules` on this machine. `gate.build` is only `npx tsc --noEmit`, so a fresh worktree's vitest tiers fail and D10 links a missing directory. Putting `npm ci` into `gate.build` would make the farm run it as the shared build with scripts on, which breaks D14's no-scripts bound."
    fix: "In D2, decide what installs `node_modules` locally, for example a `gate.build` of `npm ci --ignore-scripts && npx tsc --noEmit`. State how the farm treats that install: D14's install step is then redundant with the build, or the build's own `npm ci` runs offline from the same cache with scripts off. Carry the choice into D17's `docs/typescript-hub.md` bullet and its Review criterion."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:236
    summary: "D13 and D14 lay each tarball at a path built from its sha512 digest, but `farmwire.Dependency` carries only Name, Version, MetadataOnly and Language, and both ends find files only through `DependencyLayout.heldFiles(dep)`. No decision says how an npm dependency carries its digest, whether the wire changes (and so bumps `farmwire.ProtocolVersion`), or what npm-lock's held marker is for `markUsed` and trim."
    fix: "Add to D13 how an npm-lock `farmwire.Dependency` names its tarball, for example `Version` holding the version and the hex sha512 as `WheelVersion` folds a CPython tag, so the wire's shape is unchanged. Alternatively, add a field and state the protocol bump. Add to D14 npm-lock's held marker file and its layout path beside the content path."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:201
    summary: "D10 makes the most common TypeScript bug-fix shape, a test importing a module only the fix adds, red only when vitest records the load failure. Its fallback, 'step 3 or step 1 judges the run', turns that case unjudged or failed, which defeats the decision's purpose, and the record states no such bound. Python counts a collection error as red."
    fix: "Once F1's observation is made, rewrite D10 step 2 on vitest's observed JUnit shape for a load-failing file. If vitest records no testcase, judge red from what it does record, such as a file-level testsuite error or failure. Otherwise state the bound in D10 and in D17's `docs/typescript-hub.md` bullet: such a fix reads unjudged. Name the recording in the D10 acceptance criterion."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:188
    summary: "D10's 'the check starts reading `red_first_shared_build`' changes Python red-first without saying so. Today no code skips `gate.build` in a red-first checkout: `buildsFirst` reads only the tier's SharedBuild, every Python tier sets `shared_build: true`, and the build runs in the checkout against the linked `.venv`, though `docs/python-hub.md:111` claims it does not. Python's row says false, so its build would stop."
    fix: "In D10, state today's behaviour with its evidence (`internal/gatecli/build.go` `buildsFirst`, `internal/gatecli/run.go` checkoutRoot), and state that reading the field stops the build in Python red-first, making `docs/python-hub.md`'s Red-first claim true, while .NET (true) keeps it. Add to the D10 criterion a check that a Python red-first run with a `shared_build` tier runs no build."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:83
    summary: "D3 says the farm wire's `VSTest` and `JUnitResults` booleans are replaced. Only `JUnitResults` is on the wire (`internal/farmwire/runmessages.go`). `VSTest`, `ResultsFile` and `JUnitResults` are `farmcore.RunFacts` placement facts, and `RunBar` holds three counter-specific bars that D3 leaves hard-coded, so the next counter edits farmcore again, against the Goal's audit."
    fix: "Rewrite D3's wire sentence: the wire's `JUnitResults` becomes the results format by name. Add that each counter kind's declaration in `internal/langtable` states what farm placement needs: whether its counts come from console output, which bars a results file, and whether a results file allows more than one invocation. `farmcore.RunFacts` then carries those declared facts in place of `VSTest` and `JUnitResults`, set in `internal/gatecli/farmroute.go` from the declaration."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:109
    summary: "D5 calls `ParseMintedCSharpID` a function with 'one caller'. It has three call sites: `internal/planparser/targetdirs.go:301` and `internal/planglyph/resign.go:97` and `:132`. The `targetdirs.go` call is a C# fallback that runs for every glyph-language plan, in a file the D5 scan exempts, so a named-alphabet branch in shared code survives D5."
    fix: "In D5's last bullet, name the three call sites. Decide that the `targetdirs.go` fallback goes behind the plan kind, as a parse of a minted id that the csharp kind supplies and other kinds lack, and that the `resign.go` callers reach it through the csharp plan kind's re-sign code."
  - id: F8
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:186
    summary: "D10 reuses the shared test-side rule (`isTestSide` in `internal/gatecli/redfirstpython.go`): a test file, a conftest, or a file under a `dir_suffixes` directory. The typescript row sets `dir_suffixes: []`, so a changed helper under `test/`, `tests/` or `__tests__/` keeps the base's text. A new test that imports a helper the change adds then fails to load on the base and reads red whatever the bug, a false red. The rule also hard-codes Python's conftest name in what D10 makes a shared helper."
    fix: "In D2, set the row's `test_files.dir_suffixes` to the TypeScript test directories, such as `test`, `tests` and `__tests__`, or state the false-red bound in D10. In D10, say that the shared helper takes the conftest-like file names from the language's import reader (D8), not from a Python constant."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:190
    summary: "Nothing checks D10's 'the tier's `dir` must be vitest's root', and no bound is stated. A vitest config that sets `root`, or `test.projects` or a workspace file, makes classnames relative to another root, so every TypeScript red-first reads unjudged with no cause named."
    fix: "In D10, state the bound: a tier whose vitest root differs from its `dir`, or that runs vitest projects, gets no judged red-first and reads unjudged. Or decide that when no testcase's joined classname matches any test file the run selected, the unjudged message names the root mismatch. Add the bound to D17's `docs/typescript-hub.md` bullet."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:176
    summary: "D9 reads `paths` only from the tier dir's `tsconfig.json`, and goes Whole only for another `tsconfig*.json` directly in the tier dir. A nested `packages/a/tsconfig.json` alias, such as `@a/*`, is read as a package, so a change it reaches selects too few tests, and D9's bound list does not name the case."
    fix: "In D9, make the derivation Whole when any `tsconfig*.json` below the tier dir, not only in it, sets `paths` or `baseUrl`, or name the nested-tsconfig case in D9's bound. Add a nested alias tree to the D9 criterion's Whole cases."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:214
    summary: "D11 never passes `--passWithNoTests`, so a narrowed call that hands a vitest tier test files its `include` globs do not match makes vitest report no test files and exit non-zero, which fails the tier. A pytest tier in that case passes with zero tests. The support log's claim that D10 and D11 do not rest on the filter-miss exit code is false for narrowed calls."
    fix: "In D11, decide how the gate treats a narrowed vitest invocation that ran no test file. Either the counter reads a JUnit file with no testcase and exit 1 as a pass with zero tests, or the gate passes `--passWithNoTests` on narrowed invocations only and keeps it off red-first runs, where D10 step 3 judges. Correct support-log.md line 44 to match."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:230
    summary: "D13 reads only lock entries whose key lies under `node_modules/`. Read as a key prefix, that drops nested workspace dependencies such as `packages/a/node_modules/lodash`, so the farm lacks their tarballs and the offline install fails, though D1 says workspaces run on the farm."
    fix: "In D13, read every `packages` entry whose key holds a `node_modules/` path segment, at any depth, and skip only the root entry (key \"\") and the workspace package entries (keys with no `node_modules/` segment). Add a nested workspace dependency to the D13 criterion's recorded lock."
  - id: F13
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:164
    summary: "Tool facts stated with no pin. D9 claims TypeScript bundler resolution (extension substitution, `index`, `paths` against `baseUrl` or the declaring config) while vitest resolves at runtime through Vite's resolver. D12 claims the nodejs.org tarball layout (`bin/node`, `lib/node_modules/npm`, top-level `LICENSE`). D2 names `.vitest` as a vitest tool path. None cites its source or an observed result."
    fix: "For each claim, add its pin to the Decision: the TypeScript handbook's moduleResolution page at the version read for D9, plus whether Vite's resolver matches for the `.js`-to-`.ts` and `paths` cases (Vite reads no tsconfig `paths` without a plugin); a listing of an official `node-vX-linux-x64.tar.xz` for D12; vitest's cache directory doc at v5.1.2 for D2's `.vitest`, or drop `.vitest` if vitest writes no such directory. Where F1's Node install makes it possible, an observed listing or run replaces the doc."
  - id: F14
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:221
    summary: "D12's layout check does not prove a self-contained binary. A Homebrew-on-Linux keg or an nvm source build has the same layout under the home directory, but its `node` links shared libraries that are never sent, so the run fails on the farm instead of staying local with the promised cause."
    fix: "In D12, state this as a bound, or add a check that keeps the run local when the resolved `node` links a shared library outside the base system set, read from its ELF dynamic section with `debug/elf`."
  - id: F15
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:246
    summary: "D14 has npm-lock's `settings` give each run a cache in `{temp}` whose `_cacache/content-v2` links to the shared content. The server dependency `settings` seam takes only the cache root and returns environment entries (`internal/farmserve/dotnet.go`, `internal/farmserve/python.go`), so no decision says what creates the run's cache directory and link, or when."
    fix: "In D14, state that the install-step seam, or a run-preparation method of the server dependency kind, gets the run's temp directory and creates `<temp>/npm-cache/_cacache` with its `content-v2` link before the install step, and that `settings` sets `npm_config_cache` to that directory."
  - id: F16
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:253
    summary: "A build-keyed farm request reuses a kept build tree (`internal/farmserve/runsession.go`). D14's install step runs before the build on every run, so the kept tree stores the installed `node_modules`, and every reuse copies it into RAM for `npm ci` to delete. The record is silent on it."
    fix: "In D14, state whether a kept tree of an npm-lock run is stored without `node_modules`, or accept the copy as a stated cost."
  - id: F17
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:126
    summary: "D6 removes only the farm server's old `pythonwheels` RAM-root directory. The hub's old fetch root, the `wheels` directory under the farm directory (`internal/gatecli/farm.go` `farmWheelDir`), and a shared-cache server's linked directory stay orphaned."
    fix: "In D6, name both old locations, the hub's `<farm dir>/wheels` and the shared cache directory `linkSharedCaches` points at, as removed by the side that owns each, or state that they are left behind."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:249
    summary: "D14 says `usageMarker` marking means 'a trim never removes them under a run'. The marker only stamps a held marker's time for eviction order, and the slot grant is what keeps trim away from a live run (`internal/farmserve/python.go` `markUsed` comment)."
    fix: "Reword D14's sentence: npm-lock marks each tarball a run's lock names as used through the `usageMarker` seam, so trim evicts the least recently used first, and the run's held slots keep trim from running under it."
  - id: F19
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:238
    summary: "D13 names local causes for non-registry sources and missing sha512, but not for an `https` `resolved` URL on a registry that needs authentication, where the hub's fetch gets 401 or 403 and the call fails instead of staying local."
    fix: "In D13, add that a tarball fetch refused with 401 or 403 keeps the run local with a cause naming the entry and its registry host."
  - id: F20
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:269
    summary: "D15's 'no change lym adapts to' covers quarry v0.5.0 to `548bf08`, while the pin is v0.6.0, which is tagged after a further round trip, so the claim says nothing about the tag lym will pin."
    fix: "In D15, limit the claim to `548bf08`, and state that the alphabet part reads the v0.5.0 to v0.6.0 changes when it bumps the pin."
  - id: F21
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:332
    summary: "The D3 criterion's farm test 'sends a vitest JUnit tier's run', but a real vitest run on the farm needs D12's toolchain and D13/D14's dependencies, while D3 is a refactor part filed before them."
    fix: "In the D3 criterion, name a tier command that writes a recorded vitest JUnit file into the farm's results path, so the test needs no Node, or move the test to D12 to D14's criteria."
---

### [BLOCKING] Unobserved npm and vitest facts left to later tests
**Location:** `_lym/discussion/decision-record.md:305`
**Issue:** The record names its two npm facts as pinned by D14's real-npm test, but the test cannot run here because Node is absent (Open risks, Q10).
The same holds for the lock's platform fields, which D13 reads but npm's lock doc does not list, and for vitest's recording of a file that fails to load, which D10's red rule rests on.
This is a deferred research question under the rubric.
Getting Node onto the machine, or accepting the deferral, is the parent's call, so the class is `decision`.

### [MEDIUM] Nothing makes the worktree's node_modules
**Location:** `_lym/discussion/decision-record.md:65`
**Issue:** Three lenses found this independently. Python's `gate.build` makes `.venv`; TypeScript's makes nothing. The obvious fix collides with D14's no-scripts bound on the farm.

### [MEDIUM] An npm dependency cannot name its digest on the wire
**Location:** `_lym/discussion/decision-record.md:236`
**Issue:** `farmwire.Dependency` and `DependencyLayout.heldFiles` give the farm no digest to build `_cacache/content-v2/sha512/<hex>` from, and npm-lock has no held marker for `markUsed`.

### [MEDIUM] A load failure on the base may read unjudged
**Location:** `_lym/discussion/decision-record.md:201`
**Issue:** The fallback leaves the main TypeScript red case unjudged, unlike Python's collection-error-is-red rule, and states no bound.

### [MEDIUM] D10 silently changes Python red-first's build
**Location:** `_lym/discussion/decision-record.md:188`
**Issue:** Today Python red-first runs `gate.build` in the checkout, and the Python doc says otherwise. Reading the field stops it, and the record says nothing about this.

### [MEDIUM] Counter-specific farm placement bars stay hard-coded
**Location:** `_lym/discussion/decision-record.md:83`
**Issue:** `VSTest` lives in `farmcore.RunFacts`, not on the wire, and `RunBar`'s counter bars are a place the next counter would need code beyond its kind.

### [MEDIUM] ParseMintedCSharpID has three callers, one a shared C# fallback
**Location:** `_lym/discussion/decision-record.md:109`
**Issue:** The `targetdirs.go` fallback is a C# branch in language-neutral code that D5 neither moves nor scans.

### [MEDIUM] The test-side rule gives false reds for TypeScript helper directories
**Location:** `_lym/discussion/decision-record.md:186`
**Issue:** With empty `dir_suffixes`, changed helpers under `test/` or `__tests__/` keep the base's text, so a new test importing a new helper fails on the base whatever the bug.

### [MEDIUM] No bound for a vitest root other than the tier dir
**Location:** `_lym/discussion/decision-record.md:190`
**Issue:** Nothing checks the "must be vitest's root" rule; a mismatch turns every red-first unjudged with no cause named.

### [MEDIUM] Nested tsconfig paths aliases escape D9
**Location:** `_lym/discussion/decision-record.md:176`
**Issue:** An alias declared below the tier dir reads as a package, so too few tests are selected, and the bound list does not name the case.

### [MEDIUM] A narrowed vitest tier with no matching file fails
**Location:** `_lym/discussion/decision-record.md:214`
**Issue:** Without `--passWithNoTests`, vitest exits non-zero when a narrowed share matches no file of the tier, unlike pytest's zero-test pass.

### [MEDIUM] Nested workspace lock entries are dropped
**Location:** `_lym/discussion/decision-record.md:230`
**Issue:** A key such as `packages/a/node_modules/lodash` is a dependency the farm needs, but a key-prefix rule drops it.

### [MEDIUM] Resolution, tarball layout and vitest paths are unpinned
**Location:** `_lym/discussion/decision-record.md:164`
**Issue:** D9, D12 and D2 state tool behaviour without a cited source or an observed result. D9's TypeScript resolution claim is also not Vite's runtime resolution.

### [LOW] Layout match is no proof of a self-contained node
**Location:** `_lym/discussion/decision-record.md:221`
**Issue:** A source-built or Homebrew node with the tarball layout passes the check and fails on the farm.

### [LOW] No seam creates the per-run npm cache link
**Location:** `_lym/discussion/decision-record.md:246`
**Issue:** The `settings` seam returns environment entries only; it cannot create the per-run cache directory or its link.

### [LOW] Kept trees store node_modules
**Location:** `_lym/discussion/decision-record.md:253`
**Issue:** Each reuse of a kept build tree copies an installed `node_modules` that `npm ci` then deletes.

### [LOW] Old wheel directories are left orphaned
**Location:** `_lym/discussion/decision-record.md:126`
**Issue:** The hub's old fetch root and the shared-cache target are not removed.

### [LOW] usageMarker is not the guard against trim
**Location:** `_lym/discussion/decision-record.md:249`
**Issue:** The marker orders eviction; held slots are what keep trim away from a live run.

### [LOW] No local cause for an authenticated registry
**Location:** `_lym/discussion/decision-record.md:238`
**Issue:** A 401 or 403 fetch fails the call instead of keeping it local.

### [LOW] The quarry claim covers a different commit from the pin
**Location:** `_lym/discussion/decision-record.md:269`
**Issue:** The claim reads up to `548bf08`, but the pin is v0.6.0.

### [LOW] The D3 farm test needs parts filed after D3
**Location:** `_lym/discussion/decision-record.md:332`
**Issue:** A real vitest farm run needs D12 to D14; the criterion names no stand-in.

## Rejected

- Open risk on `pyt-septim-farm-trial` ordering: it names the trial and leaves the ordering to the parent, and nothing the parent must settle before the record is usable conflicts with it.
- Quarry v0.6.0 untagged (Q11): the board entry itself says the first part bumps the pin once the tag exists, so it is settled, not open.
- Duplicates merged: the node_modules gap (interactions 1, existing-paths 2, walkthrough 1) is F2; the npm digest gap (interactions 3, existing-paths 3, walkthrough 2) is F3; the load-failure fallback (walkthrough 3, bound-breaker 4) is F4; the Python build change (existing-paths 1, bound-breaker 3) is F5; the `VSTest` placement (existing-paths 6, walkthrough 5, bound-breaker 1) is F6; `ParseMintedCSharpID` (walkthrough 4, bound-breaker 2) is F7; the old wheel directories (existing-paths 5, bound-breaker 11) are F17.
