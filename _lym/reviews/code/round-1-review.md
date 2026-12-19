---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: handler
    location: pattern/PATTERN-test-speed.md:219
    summary: The crash-report .NET test lost its upkeep marker and now runs at every task key that lists tier5 on a watched change, which the upkeep rule's whether-or-not-watched clause forbids, and the stated reason that tier5 keeps it out of every task gate is false
    fix: "Choose one. (a) Accept a .NET build in task gates on a watched change: reword the carve-out at pattern/PATTERN-test-speed.md:219 to say plainly that the tier5 .NET test runs at a task key whose change touches a gate.tiers.tier5.watch_paths path, and why that is accepted there although a //lym:watch .NET test still names upkeep; and replace the reason in _lym/landing/summary.md:33-35 (\"tier5 already keeps the test out of every task gate\") with that same true account. (b) Keep it out of task gates: put a //lym:only marker back on TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime naming a key that runs tier5 at release, and keep the PATTERN text as it was. Unverified for (b): a marker naming a key gate.gates does not hold refuses every gate (PATTERN-test-speed, Slow checks section), so a marker naming release would refuse every call until the hub orch declares gates.release, so (b) must wait for that config. The commit message of ee115404 cannot change, since no amend is allowed."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/benchmarks/running-tests.md:9
    summary: The tier rule (a tier above tier0 only for a real substrate, never merely for being slow) and PATTERN-test-speed's lowest-tier rule are left standing, and tier5 contradicts both, since its tests need only what tier1 needs
    fix: "In docs/benchmarks/running-tests.md:9, keep the substrate rule but name tier5 as its one exception: release tests, which need what tier1 needs, run in tier5 because they matter at release, not on each change. In pattern/PATTERN-test-speed.md:414, add the same exception to the bullet \"A behavior is tested at the lowest tier its real modules run in\", pointing at the `tier5` runs at release section in the same file. Leave PATTERN.md unchanged: the background's new section already says which tests name tier5."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/watchpaths.go:23
    summary: The rule for which calls narrow a watch_paths tier (a --gate key, no explicit targets, scope card, diff or own) is worked out in the shell and no test covers it, so if it broke, task gates could run tier5 on every change or explicit-target calls could silently skip it
    fix: "Move the condition into gatecore: replace WatchPathsFacts.Narrows with KeyScope (the key's scope string) and HasTargets (explicit targets given), and have WatchPathsShares return nil, nil unless Gate is non-empty, HasTargets is false and KeyScope is card, diff or own (internal/gateslot's ScopeOwn constant is exported; card and diff are unexported there, so either export them or keep the string literals withWatchPathTiers uses today). In internal/gatecli/watchpaths.go:20-35, fill KeyScope from cfg.Gates[request.gate].Scope and HasTargets from len(request.targets) > 0, then return sc unchanged when WatchPathsShares returns no shares. In internal/gatecore/watchpaths_test.go's TestWatchPathsShares, replace the row ACallThatDoesNotNarrowLeavesTheTierAsItIs with rows for a key of scope all, explicit targets, and a call with no --gate, each expecting no share and no line. Also add a row for scope own with a touched tier. Unverified: that each new row fails once the matching branch is removed."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecore/watchpaths.go#WatchPathsShares
    summary: Under --no-carry or a tier's carry false, an untouched watch_paths tier still runs whole (scopeInvocations takes tier.NoCarry before the empty-modules case), while the call prints that it runs no test of the tier
    fix: "Add NoCarry bool to gatecore.WatchPathsTier. In internal/gatecli/watchpaths.go, set it from request.noCarry || tier.NoCarry. In WatchPathsShares, give an untouched tier with NoCarry the share TierShare{Whole: true} and a line saying it runs whole because the call or the tier keeps nothing carried, which matches what internal/gatecli/tiers.go's scopeInvocations already does with tier.NoCarry. Add that case as a row of TestWatchPathsShares. Add the --no-carry and carry: false case to the watch_paths text in internal/gatecli/doc.go, internal/gateslot/template.yaml and the Tier.WatchPaths comment in internal/gateslot/tiers.go."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1412
    summary: docs/overview.md and docs/gate-farm.md still say a production deploy with a release key signs a release and restarts the listeners, but the deploy now does neither when the release gate fails
    fix: "In docs/overview.md:1412-1413 and docs/gate-farm.md:326, say that a production deploy with a release key first runs the hub's release gate key (lym gate test --wait --gate release) with the lym it installed, and writes the signed release and runs replace-listener only when that call passes. When the call fails, lym stays installed and no release is written."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: tools/deploy/main.go:127
    summary: The deploy's failure line always says to fix what it reports and land the fix, but when the hub declares no release key, which is the case until the hub orch applies the config, lym refuses the call and no landing helps
    fix: "In tools/deploy/main.go:125-128, change the way forward to cover both causes: when lym refused the call because the hub's gate.yaml declares no gates.release key, declare it from the prime with lym config gate; when a test failed, fix it, land the fix, then deploy again. Name the key by gateslot.ReleaseGateKey as the code does now."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:37
    summary: The proposed tiers.tier5 config leaves out the env the moved tests ran under in tier1 and tier2 (GOFLAGS with -timeout=20m, -trimpath, -p and -parallel, and GOMAXPROCS 4), so once applied the tests run under go test's default 10-minute binary timeout and different flags
    fix: "In _lym/landing/summary.md:37, add to the tiers.tier5 entry the env tier1 and tier2 set in the hub's gate.yaml, GOFLAGS '-trimpath -p={parallel} -timeout=20m -parallel=12' and GOMAXPROCS \"4\", plus parallel 4 and timeout_min 30, beside LYM_TEST_TIER \"5\". The hub orch then applies the tier with the settings the tests ran under."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/watchpaths.go:36
    summary: When the merge base cannot be read, the warning withWatchPathTiers logs through taskChangePaths says the change is ranked and that the key keeps its watch_paths tiers whole; nothing is ranked, and the tiers are made to run whole rather than kept
    fix: "In internal/gatecli/watchpaths.go:36, pass as the last argument to taskChangePaths a phrase that fits the template, such as \"runs its watch_paths tiers whole\" in place of \"its watch_paths tiers whole\". If the word rank still misleads, rename taskChangePaths' rankKey parameter to key and change its two Warn texts in internal/gatecli/scope.go:533 and :540 to \"to match the change against \"+key, checking the risk caller's wording reads correctly after the change."
---

### [MEDIUM] The crash-report .NET test now runs in task gates, and the stated reason is false

**Location:** `pattern/PATTERN-test-speed.md:219`, with `internal/farmlive/crashreport_integration_linux_test.go:23` and `_lym/landing/summary.md:33`

**Issue:** Before this change the test was tier2 with `//lym:only upkeep`. Every task key skipped it, and only the board-tidy agent's upkeep run on main and a hand run ever ran it.
Now it runs at the release key, by hand, and at every task key that lists tier5 whenever the change touches a `watch_paths` path. The summary's own list of those paths includes `internal/farmlive`.
The rule this bullet amends says a test that builds a real .NET project names `upkeep` "whether or not it is watched". So a watched .NET test is meant to stay out of task gates too, and the tier5 carve-out reverses that with no reason given.
The commit message of `ee115404` and the summary say "tier5 already keeps it out of every task gate", and the diff's own `WatchPathsShares` shows that is not true.
The marker cannot simply stay as `upkeep`, because the upkeep key refuses a marked test of a manual tier it does not list.
Keeping the test out of task gates by marker, or accepting it there, is a choice for the author.
The code-affected-set lens raised the misstated reason as a LOW finding; it is merged here.

### [MEDIUM] tier5 contradicts the tier rule the diff left standing

**Location:** `docs/benchmarks/running-tests.md:9`, with `pattern/PATTERN-test-speed.md:414`

**Issue:** The diff edits this sentence (five tiers become six) but keeps its rule that a test earns a tier above `tier0` only for touching a real substrate, never merely for being slow.
tier5's own table row says it needs "what `tier1` needs", and its tests moved because of their cost and the time they matter, not because of a new substrate.
PATTERN-test-speed:414 still requires the lowest tier a behaviour's real modules run in.
The PATTERN.md entry asks for the lowest *fitting* tier, and the new "`tier5` runs at release" section says which tests name tier5, so I read the entry as satisfied and raise no BLOCKING finding.
The two rule texts, though, now contradict the tier they describe.

### [MEDIUM] No test covers which calls narrow a watch_paths tier

**Location:** `internal/gatecli/watchpaths.go:23`

**Issue:** `WatchPathsShares` takes `Narrows` as a given fact, and its tests set it by hand.
The rule that decides it lives in the shell, and no test covers it: a `--gate` key, no explicit targets, and scope card, diff or own.
If the rule broke, explicit targets could stop running tier5, or a task key could lose the share and run tier5 on every change. No test would catch either.
The new core test has one row that does not narrow, with `Narrows` left false, so it checks nothing about which keys narrow.

### [LOW] Under --no-carry an untouched watch_paths tier runs whole but the call says it runs none

**Location:** `internal/gatecore/watchpaths.go#WatchPathsShares`

**Issue:** `planTierRuns` folds `request.noCarry` into `tier.NoCarry` (internal/gatecli/tiers.go:159).
`scopeInvocations` then returns `runsWhole` for `tier.NoCarry` (tiers.go:382) before it reaches the empty-modules case.
So under `--no-carry`, or on a tier with `carry: false`, an untouched tier5 runs whole while stderr says the key "runs no test of tier5".
The harden wiring's `--no-carry` calls pass explicit targets, so this reaches only a hand call or a tier configured that way.

### [LOW] Deploy docs still say a release is always signed

**Location:** `docs/overview.md:1412`, with `docs/gate-farm.md:326`

**Issue:** Both say a production deploy on a machine with the release key signs a release, and overview adds that it runs `replace-listener`.
After this diff the deploy does both only when the release gate passes.

### [LOW] The deploy's way forward is wrong when the hub has no release key

**Location:** `tools/deploy/main.go:127`

**Issue:** Until the hub orch applies `gates.release`, every signing deploy runs `lym gate test --gate release`, which refuses an unknown key (internal/gatecli/doc.go:70).
The deploy then ends with "fix what it reports, land the fix, then deploy again".
The fix in that case is a config write from the prime, and no landing helps.

### [LOW] The proposed tier5 config drops the env the moved tests ran under

**Location:** `_lym/landing/summary.md:37`

**Issue:** The hub's tier1 and tier2 set GOFLAGS (`-trimpath -p={parallel} -timeout=20m -parallel=12`), GOMAXPROCS 4, parallel 4 and timeout_min 30.
The summary's tier5 lists only `LYM_TEST_TIER`, `manual`, `prebuilt_lym`, the command and `watch_paths`.
Applied as written, the release tests run under `go test`'s default 10-minute binary timeout with different flags, and a slow release run could time out where it passed before.
The dotnet need of the crash-report test is unchanged: it skips without `dotnet` on PATH, as it did in tier2.

### [NIT] The watch_paths warning says the change is ranked

**Location:** `internal/gatecli/watchpaths.go:36`

**Issue:** `taskChangePaths` builds its warning for the risk ranking.
Reused here, it says it could not read the change "to rank the change under gate.tiers.<tier>.watch_paths; the key keeps its watch_paths tiers whole", and neither half describes what happens.

## Rejected

- code-scope lens: no findings. I agree that every Goal point and the added entry are built or deferred by the record.

## Focus notes

- Routes to a tier's share: explicit targets, `--all`, marked, `--tier0-base` and a key of scope all (with or without `--diff`) leave `withWatchPathTiers` out or have it not narrow. Computed, `--base`, `--card` and the CardAsDiff route all pass through it after `derive`, and its share overwrites the derived one. No later step in run.go rewrites `sc.tiers`.
- A whole share runs `all_targets` with `{test_targets}` filled from the packages that hold a tier5 test, so only farmlive's binary starts. An empty share plans no invocation and writes no green entry, so a release call cannot carry it (F4 is the one exception).
- Release call from the prime: `allScope` finds no parent branch and stays whole. tier5 sets neither `diff_only` nor low-path narrowing, and a carry needs a whole entry on the same tree, or on an ancestor over an inert-only diff. I found no shortcut that signs a release without a tier5 run on that code.
- The window before the config lands: task gates and Finalize run no farmlive test, and a signing deploy refuses to sign (F6). The decision record accepts this window.
- No reference to a tier range ending at tier4 is left. The reordered `TestConfig_Inert` rows still check what their names say, and the moved first match makes the `WatchedChange` check meaningful.
