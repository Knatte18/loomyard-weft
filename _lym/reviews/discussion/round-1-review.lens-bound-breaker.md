```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and claim about existing code the record makes.

**Claims attacked**

1. D2, its rule for which families move: a rule is moved only when a test reaches it today through a real hub, a spawned process, git or a watcher loop. **Broken** for `internal/orchengine` and partly for `internal/driftengine`.
2. D2, its rule that a rule already pure does not move: **broken**, because `metaDirFor` and `recordUsageLimit` are already pure and still sit in D2's moving list.
3. D2, its bound that a moved function holds no wait, sleep, lock or spawn and every wait loop stays in a file `daemonwakeups` lists: **held**. `nextFreeBackup` does `Lstat` I/O, but its numbering can become a function over a set of existing names.
4. D3, its rule that `lymnet/farmserve/starthost_test.go` becomes the rig for the connect, lease and polling helpers: **broken** by the file's build constraint.
5. D3, its rule that a `tier0` rig and a `tier1` rig are separate files: **broken** for `lymnet/farmserve`, whose one rig file takes both tiers' helpers.
6. D4/D5, the rule that tests cited in a `pattern/` background stay under their names, trimmed to the rule cited, against "each trimmed to one case of its substrate effect": **broken**. The trim rule can drop clauses that `PATTERN-gate-farm` cites, including ones cited without a test name.
7. D4, the claim that each producer has an existing test (baseline, await, expect, judge): **held**. Judge's test is `TestJudgementGate` over `NewJudgementGate`.
8. D5, the rule that a `//testtiming:keep` marker goes with its test, against D6's fold of several kept tests into one table: **broken**.
9. D6, its bound that no guard loses a check: **broken** through `TestFileLength_FailuresNameTheFix`.
10. D6, its promise that each case runs under the same gate keys: **broken**, because it is stated only for a marked test folding into another.
11. D6, the fold of `TestCLITree_EveryCommand` into one `tier0` table: **broken** if the table runs in parallel, because the test calls `t.Chdir`.
12. D7, the claim that each call's test counts in `calls` show the tier ran each package: **broken**.
13. D7, the claims that `internal/orchengine` has no `tier1` test and `lymnet/farmserve` prints no cost line: **held**.
14. D7, the claim that the package's `tier: 1` row has a `latest` entry: **held** as code (`report.go:515`), but no observed result or pin is recorded.
15. The `test-growth-guard` line under Open risks, saying its count is not yet defined: **broken**.
16. The claim that `lymnet/farmserve` calls `lymnet/farmcore` for admission alone: not attacked, since it is outside what I could reach.

**Findings**

- **BLOCKING | design | decision-record.md D6, third bullet** — `TestFileLength_FailuresNameTheFix` is the only test of `fileLengthFailures`, the cap and ratchet rules. Every expected string in it carries Go-filled numbers, and there is no separate self-test for it to become a row of.
  - Counterexample: read as wording, it is deleted and the ratchet rules are left untested. Folded into `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, it inherits `//lym:only darn-guards finalize` and leaves every task gate.
  - Either way the bound "no guard loses a check" breaks.
  - Evidence: `cmd/lym/filelength_test.go:102-104` and `:122-149`.
- **MEDIUM | design | decision-record.md D6, marker rule** — The rule is one-way. It bars a marked test from folding into one with other markers, but not an unmarked test from folding into a marked one, so the plan can move unmarked cases into a `//lym:only` guard and change their gate keys.
  - Evidence: `cmd/lym/filelength_test.go:103`; the record's D6, fourth bullet.
- **MEDIUM | consistency | decision-record.md D5 "A test carrying `//testtiming:keep`…" and D6, fourth bullet** — The wiring fold merges seven kept tests into one table, so their markers would stack on one test.
  - `PATTERN-test-speed` says "Two stacked keeps stay an error".
  - Evidence: `cmd/lym/main_test.go:62`, `exitcode_test.go:45,91,133`, `jsonhelp_test.go:75`, `shortcuts_test.go:63`, `prerunlogging_test.go:40`; `pattern/PATTERN-test-speed.md:185`.
- **MEDIUM | design | decision-record.md D3, `lymnet/farmserve` bullet** — `starthost_test.go` builds only on `unix`, while `serve_test.go`, `connection_test.go` and `update_test.go` have no build constraint.
  - Moving their connect-and-lease helpers into the rig breaks the `!unix` build of the test binary, and no gate catches it: the cross-compile guard builds production code for Linux only.
  - It also puts `tier0` and `tier1` helpers in one file, against D3's own split.
  - Evidence: `lymnet/farmserve/starthost_test.go:1`, `starthost_other_test.go:1`; the helpers at `serve_test.go:69`, `connection_test.go:76`, `update_test.go:34`; `cmd/lym/crosscompile_test.go:2,66`.
- **MEDIUM | design | decision-record.md D4 (`lymnet/farmserve` `tier1`) against D5 "Kept"** — "each trimmed to one case of its substrate effect" can cut checks that `PATTERN-gate-farm` cites.
  - `TestRunnerNamespacesAndMounts` asserts the install-dir mask, no capability, the RAM-root view, read-only `/` and loopback.
  - Two of those (mask and no capability) are cited without a test name ("`lymnet/farmserve`'s namespace tests hold both"), which D5's keep rule does not protect.
  - `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` is cited for three effects: forced command, ports and refusal of an unnamed key.
  - Evidence: `pattern/PATTERN-gate-farm.md:24,27,42-45,60`; `lymnet/farmserve/namespace_integration_linux_test.go:79-133`; `sshd_integration_linux_test.go:194`.
- **MEDIUM | design | decision-record.md D2, `internal/orchengine` family and the drift meta-directory family** — D2's premise does not hold for these families.
  - `internal/orchengine` has only `tier0` test files, and they drive `Watcher.Tick` over in-memory fakes (`watchEnv`, `fakeSession`, `fakecreel`), not through a real hub, process, git or loop.
  - `recordUsageLimit` is already a pure function over `State`, and `metaDirFor` is a pure one-liner, yet D2 lists the usage-limit choice and the meta-directory placement as moving.
  - Evidence: `internal/orchengine/usagelimit.go:28`, `watcher_test.go:224-305`; `internal/driftengine/paths.go:97`.
- **MEDIUM | design | decision-record.md D7 and its Review criterion** — The proof that a measuring call reached each package rests on `calls`, which holds one call's test counts summed over every package. It cannot show that each of the six packages ran.
  - The per-package proof would be each `tier: 1` row's `latest.measured`, which is later than the call's start.
  - Neither the shape of `latest` nor an observed output is pinned. The report run today shows only `tier: 2` rows with no `latest` for these packages.
  - Evidence: `internal/gatecli/report.go:500-516`, `:571-576` (`callCounts`); `lym gate report --help` text; `.scratch/report.json`.
- **MEDIUM | consistency | decision-record.md Open risks, `test-growth-guard` line** — The line says the peer run's count is not yet defined, but the peer's code defines it.
  - It counts top-level tests plus `t.Run` call sites, "so a table-driven test's loop counts once however many rows its table holds".
  - Folding narrow tests into rows therefore lowers the count, and the risk can be dropped, with the fact recorded under Constraints.
  - Evidence: `/home/knatte/Code/loomyard-LYMHUB/test-growth-guard/internal/testreach/testcounts.go:17-24`.
- **LOW | design | decision-record.md D6, fourth bullet** — `TestCLITree_EveryCommand` calls `t.Chdir` and runs serially. Folded as a row of a table whose rows call `t.Parallel`, `t.Chdir` panics, so the fold needs that row kept serial or the test kept apart.
  - Evidence: `cmd/lym/clitree_test.go:101-105`.

No throwaway repositories were created.

Tool calls:
1. Grepped the namespace, probe and sshd integration tests for their asserted cases: the manifest had the citations but not what the cited tests assert.
2. Grepped the drift producers, `TestJudgementGate` and `nextFreeBackup`: needed to test D4's producer-test claim and D2's backup-numbering bound.
