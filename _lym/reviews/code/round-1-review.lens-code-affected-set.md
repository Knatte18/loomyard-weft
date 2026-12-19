```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: for each change the diff makes, I checked everything that reads, asserts or describes it.

**Per change, the set I found:**

- **farmlive tests moved to `tiergate.Require(t, 5)`.** Covered:
  - `docs/benchmarks/running-tests.md` tier list, intro sentence and examples
  - `pattern/PATTERN-test-speed.md` tier table and its new "`tier5` runs at release" section
  - `internal/farmlive/doc.go`
  - `PATTERN-lym-release.md` and `PATTERN-gate-farm.md`, which cite farmlive tests that still hold their rules
  - `docs/overview.md:348`
  - `cmd/lym/main_integration_test.go:209`, whose `i <= 4` counts log files, not tiers

  Not covered: the tier-assignment rule in `running-tests.md` and PATTERN-test-speed (finding 2).
- **`//lym:only upkeep` removed from the crash-report test.** Covered: the PATTERN-test-speed upkeep bullet is amended. No guard test requires .NET-building tests to carry the marker; the matches are fixtures in `gatecli`, `gatecore` and `impactset` tests. Not covered: the reason given in the commit message and summary (finding 3).
- **New `gate.tiers.<tier>.watch_paths` key.** Covered: `Tier.WatchPaths`, `tierFile`, `decodeTier` with its malformed-pattern refusal, `TierWatchPathsLeaf`, the `gatecli` keyname, `template.yaml`, `gateslot/doc.go`, `gatecli/doc.go`, `computeScope`'s doc comment, and the `config_test.go` rows. The other-scoper docs (`dotnet-hub.md:76`, `rust-hub.md:42`) describe only scope-`all` narrowing, so they are not made wrong.
- **`gateslot.ReleaseGateKey` / `release` key.** Covered: `template.yaml` comment, `gateslot/doc.go`, and PATTERN-test-speed's gate-key table. No test enumerates the gate keys in a way the new key would break (`config_test.go:89` lists template keys only).
- **Deploy runs the release gate before signing.** Covered: `tools/deploy/doc.go` and `running-tests.md:41`. Not covered: `docs/overview.md:1412` and `docs/gate-farm.md:326` (finding 1).
- **Declared PATTERN changes landed.** The directive declares none, so there is nothing to raise. `PATTERN.md` is not edited.

**Findings**

1. **MEDIUM, consistency.** The docs still describe a production deploy with a release key as always signing a release and starting the listeners again. The diff now runs the release gate first; when it fails, the deploy writes no release and runs no `replace-listener`. Neither doc says so, and both were left unchanged by the diff.
   - Location: `docs/overview.md:1412-1413`; `docs/gate-farm.md:326-327`.
   - Evidence: `docs/overview.md:1412` ("A production deploy (`go run ./tools/deploy`) on a machine that holds a release key also writes a signed release, and runs `replace-listener` in each hub whose farm is on.") and `docs/gate-farm.md:326`, against the new gate step in `tools/deploy/main.go`'s `run`, which returns before `writeRelease` and `startListeners`.

2. **MEDIUM, consistency.** The tier-assignment rule was left standing while tier5 contradicts it.
   - Location: `docs/benchmarks/running-tests.md:17`; `pattern/PATTERN-test-speed.md:414`.
   - Evidence:
     - The diff edits `running-tests.md:17` (five → six) but keeps "which tier a test belongs to is decided by one rule: a test earns a tier above `tier0` for touching a real substrate, never merely for being slow".
     - tier5's own row says it needs "what `tier1` needs". Its tests moved for cost and timing, not for a new substrate.
     - PATTERN-test-speed line 414 still reads "A behavior is tested at the lowest tier its real modules run in", and the `PATTERN.md` entry says "the lowest fitting `tiergate.Require` tier". The new "`tier5` runs at release" section adds no explicit exception to either.
     - The handler should judge whether the PATTERN side is a constraint violation (BLOCKING) or only a missing carve-out.

3. **LOW, consistency.** The commit message and summary misstate why the upkeep marker could go.
   - Location: commit `ee115404` message; `_lym/landing/summary.md`, the crash-report bullet under "Design decisions".
   - They say "tier5 already keeps it out of every task gate". In the diff's own design, a task key runs tier5 whole whenever the change touches a watched path, and `internal/farmlive` is listed there.
   - PATTERN-test-speed (diff hunk at its upkeep bullet) states it correctly: "bar one in `tier5`, which no task key runs for a change it does not watch".
   - Evidence: `internal/gatecore/watchpaths.go`'s `WatchPathsShares` and the summary's own `watch_paths` list naming `internal/farmlive`.

I could not check whether the hub's tier2 config (env, memory, slots) carried something the crash-report test needs that tier5 lacks. My `lym config gate` reads gave no tier listing: the first printed nothing and the second was refused for too many arguments.

I created no throwaway repositories.

Tool calls:
1. Grep of `PATTERN-lym-release.md` and repo docs for the deploy and signing flow — the manifest had no docs describing the deploy.
2. Read of `docs/gate-farm.md:320-335` and `docs/overview.md:1408-1418`, plus searches for gate-key lists in docs and tests — to check the deploy docs the first call found.
3. Grep of docs for `diff_only`/`tier4` siblings — to find docs describing tier keys that `watch_paths` might force.
4. Grep for a .NET/upkeep guard and `//lym:only upkeep` uses — to check whether removing the marker breaks a guard.
5. `lym config gate` filtered to the tier1/tier2 lines — the hub's tier2 config was not in context; it printed nothing.
6. `lym config gate --help` and `lym config gate get tiers` — a retry of call 5; the second command was refused for too many arguments.
