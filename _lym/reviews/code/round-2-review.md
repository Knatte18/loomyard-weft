---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-test-speed.md:219
    summary: The arbiter's ruling on F1 is not carried out, since the upkeep carve-out still reads "bar one in `tier5`, which no task key runs for a change it does not watch", which omits the ruling's reason and is false under --no-carry, and _lym/landing/summary.md:34 still says "tier5 already keeps the test out of every task gate"
    fix: "Carry out the arbiter ruling of 2026-12-19 on F1, quoted here: \"Reword the upkeep carve-out in pattern/PATTERN-test-speed.md to say that this tier5 .NET test runs at a task key whose change touches a gate.tiers.tier5.watch_paths path, and that this is accepted because a farm change must be proved before it lands. Replace \"tier5 already keeps the test out of every task gate\" in _lym/landing/summary.md with that same account.\" In pattern/PATTERN-test-speed.md:219-220, replace the clause after the comma with one saying that this does not hold for a .NET test in `tier5`: that test runs at a task key whose change touches a `gate.tiers.tier5.watch_paths` path, or under `--no-carry`, which is accepted because a farm change must be proved before it lands. In _lym/landing/summary.md, under Design decisions, replace the sentence \"The upkeep key refuses a marked test of a manual tier it does not list, and tier5 already keeps the test out of every task gate.\" with the same account: the upkeep key refuses a marked test of a manual tier it does not list, and the test runs at a task key only for a change that touches a tier5 watch_paths path or under --no-carry, which is accepted because a farm change must be proved before it lands. Keep the test with no //lym:only marker. The commit message of ee115404 holds the same false reason and cannot change, since no amend is allowed."
  - id: F9
    severity: BLOCKING
    class: consistency
    location: tools/deploy/main.go:820
    summary: The deploy's new way forward names the config key as `gates.%[1]s` by hand, so it prints gates.release instead of the full gate.gates.release and builds it outside configengine's key-name helper, which PATTERN-config-key-names forbids
    fix: "In internal/gateslot/keynames.go, add an exported `ReleaseGateKeyName() string` returning `keyName(GatesKey + \".\" + ReleaseGateKey)` (keyName wraps configengine.KeyName with the package's configModule \"gate\"; GatesKey is the exported constant internal/gatecli/keynames.go already reads as gateslot.GatesKey), with a doc comment saying it returns the full name of the gate.yaml key the production deploy runs before it signs a release. In tools/deploy/main.go:820-823, replace `gates.%[1]s` in the way-forward text with a %s verb filled by gateslot.ReleaseGateKeyName(), so the line reads `...declares no gate.gates.release, declare it from the prime with `lym config gate`...`; keep gateslot.ReleaseGateKey for the \"the release gate failed\" part. Unverified: that GatesKey holds exactly \"gates\"; read its declaration in internal/gateslot before using it."
prior:
  - id: F1
    status: open
    answer: The arbiter ruled option (a), and no commit of the range applies it; the PATTERN line is unchanged since ee115404 and the summary keeps the false reason. Carried as F1 with class consistency.
  - id: F2
    status: resolved
    answer: docs/benchmarks/running-tests.md:18 names tier5 as the one exception to the substrate rule, and pattern/PATTERN-test-speed.md:416-417 adds it to the lowest-tier bullet with a link to the tier5 section.
  - id: F3
    status: resolved
    answer: WatchPathsFacts.Narrows holds the rule in gatecore, and TestWatchPathsShares has a row that fails for each branch's break, namely no --gate, explicit targets, scope all, and scopes card, diff and own each in a row that expects a share. The fixer's reason for a Narrows method, so a non-narrowing call reads no diff, holds.
  - id: F4
    status: resolved
    answer: An untouched tier with NoCarry now takes a whole share and prints that it runs whole, which matches scopeInvocations' tier.NoCarry case in internal/gatecli/tiers.go; gatecli/doc.go, template.yaml and the Tier.WatchPaths comment say the same.
  - id: F5
    status: resolved
    answer: docs/overview.md and docs/gate-farm.md now say the deploy runs the release gate key first and signs only when it passes, leaving lym installed and no release written when it fails.
  - id: F6
    status: resolved
    answer: The way forward names both causes, and lym's Config.Gate refuses a missing key, so the first cause is real. The key name the new text spells by hand is raised as F9.
  - id: F7
    status: resolved
    answer: The tiers.tier5 entry in _lym/landing/summary.md carries the env, parallel, timeout_min, counter and all_targets.
  - id: F8
    status: resolved
    answer: taskChangePaths takes key and outcome, and each caller's outcome phrase reads correctly in the new template.
---

### [MEDIUM] The arbiter's F1 ruling is not applied to the PATTERN carve-out or the change description

**Location:** pattern/PATTERN-test-speed.md:219

**Issue:** The ruling asks for wording saying the tier5 .NET test *runs* at a task key whose change touches a `gate.tiers.tier5.watch_paths` path, and that this is accepted because a farm change must be proved before it lands.
The carve-out still reads "bar one in `tier5`, which no task key runs for a change it does not watch", which is the text from ee115404.
It gives no acceptance reason, and it is false under `--no-carry`: `WatchPathsShares` gives an untouched tier a whole share when the call keeps nothing carried, and `scopeInvocations` runs it whole.
`_lym/landing/summary.md` under Design decisions still says "tier5 already keeps the test out of every task gate", the reason the ruling says to replace.

### [BLOCKING] The deploy's way forward names the release key by hand and not in full

**Location:** tools/deploy/main.go:820

**Issue:** The F6 fix writes "declares no gates.%[1]s", which renders `gates.release`.
PATTERN-config-key-names requires a config key named in a message in full, `<module>.<dotted path>`, here `gate.gates.release`, and Go renders it through configengine's key-name helper from named constants.
gateslot already wraps that helper for its other keys, for example `RiskHighPathsKeyName`, so the deploy can take the name from gateslot.

## Focus notes

- Which calls narrow a watch_paths tier: a `--gate` key of scope card, diff or own with no explicit targets.
  Scope all, explicit targets and a call with no `--gate` leave the tier as it is.
  Each branch of `Narrows` and each case of the `WatchPathsShares` switch has a row that fails when that branch is removed.
  Reordering the switch changes only the line printed for a combination no row builds, such as a touched tier under no-carry, and every such combination still runs whole.
- `--no-carry` and `carry: false`: `planTierRuns` sets `tier.NoCarry` from both, and `scopeInvocations` runs such a tier whole, which matches what `WatchPathsShares` prints.
  An untouched tier without no-carry gets an empty share, and `runListed` prints "the scope is empty, so tier5 runs no command", which agrees with the watch_paths line.
  gatecli/doc.go, template.yaml and the `Tier.WatchPaths` comment state the same rule.
- Crash-report test: it runs at the release key, by hand, at a task key whose change touches a watched path, and at a task key under `--no-carry` on any change. See F1.
- Deploy: an undeclared `gates.release` makes `Config.Gate` refuse the call, so the deploy fails and writes no release, as the failure line and both docs say. A failing test gives the same outcome. See F9 for the key name.
