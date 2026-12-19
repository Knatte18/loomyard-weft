---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D6's third bullet and the D6 criterion are as proposed. The two-way marker rule covers `//lym:` markers only, not `//testtiming:` too: F4's fix makes the folded wiring table carry one `//testtiming:keep` line, so a rule asking exactly the same `//testtiming:` markers would bar the keep-marked fold F4 requires. Keep-marked folds are governed by D5's keep rule instead."
  - id: F2
    disposition: fixed-differently
    reason: "D4's per-clause cases, D5's Kept bullet and D8's background-clause rule are added. The self-check found two defects in the proposal as written. (1) Keeping the shared-release checks through the real mode while D2 also moved them would cover one behaviour twice, so D2's shared-release family is dropped and the real test keeps those cases. (2) No gate runs a test as root (`lymnet/farmserve/probe_test.go:37` fakes the effective uid), so the root refusal keeps its `tier0` row in `TestProbeMachine` rather than a real-mode case."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The check is made 'at or after' the call's start, not 'after', in D7 and its criterion. `internal/gatecli/report.go:331` sets `measured` to the record's start, and `:342-345` sets the call's start to its earliest record's start, so the package measured in the call's first record has `measured` equal to the call start."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer-report — discussion

## Changes

All changes are in `_lym/discussion/decision-record.md` unless marked as support-log changes.

- **F1** (fixed differently): D6's third bullet now keeps a guard's failure-message test as that guard's rule table when it asserts Go-filled values over the guard's decision function, and names `TestFileLength_FailuresNameTheFix` as such a table. A failure-message test goes only when every assertion is static wording.
  - The marker rule is now two-way for `//lym:` markers. See the disposition for why it does not cover `//testtiming:` markers.
  - The D6 criterion now asks that `TestFileLength_FailuresNameTheFix` still exists unmarked and passes.
  - D6's heading and rationale no longer say failure-text tests fold.
- **F2** (fixed differently):
  - D4's farmserve `tier1` paragraph keeps one case per cited clause, through the real mode, for `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, `TestOwnUserServerConfinesAPeersRun` and `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`. An uncited substrate test is trimmed to one case.
  - D2's shared-release family is dropped.
  - D5 Kept gains the checks the background credits without a test name: the root refusal keeps its row in `TestProbeMachine`, and the namespace mask and no-capability start stay in `TestRunnerNamespacesAndMounts`.
  - D8 gains the rule that a background clause whose check moves into a D2 row names that row's test.
  - The D5 criterion now covers both new keep rules.
- **F3**: D3's `lymnet/farmserve` bullet now puts the connect-and-lease helpers in a rig support file with no build constraint and the `_linux` helpers in a `_linux` support file. `starthost_test.go` keeps only its farm-mode host.
  - The bound on a rig's build constraint is added.
  - The 'so each test file still names one tier' clause is dropped.
- **F4**: D5's keep-marker sentence now lets a keep-marked test fold only where the target's one keep reason can name what each folded test pins.
  - D6 names the seven keep-marked tests of the fold set and gives the folded table one `//testtiming:keep` line.
  - The D6 criterion checks that line.
- **F5** (fixed differently): D7 proves that a call ran each package by the package's `tier: 1` row's `latest.measured`, not by the `calls` test counts.
  - It pins `latestCost` and the observed report at base `ffbdc9460`.
  - The `Review: D7` criterion is changed to match.
- **F6**:
  - The meta directory's placement is dropped from D2's `internal/driftengine` line, and `metaDirFor` is named among the rules that are already pure.
  - D2's `internal/orchengine` families are dropped, with the reason. The self-check made that reason precise: the watcher-loop tests of `watchloop_test.go` reach the loop's own control, which stays in the loop, and `recordUsageLimit` reaches no hub, process or git.
  - D1's heading and text, D4's `internal/orchengine` line and the D2 criterion are changed to match.
- **F7**: The `test-growth-guard` open risk is deleted, and a Constraints bullet states its count from the peer's `TestCounts` doc. I read that doc this session in the `test-growth-guard` worktree.
  - Support-log change: the ledger entry for bound-breaker 4 now notes the replacement.
- **F8**: `TestCLITree_EveryCommand` is out of the wiring fold and stays a serial test in `cmd/lym/clitree_test.go`.
  - D8's first bullet and the `Review: D8` criterion now cover test files, and moves and merges as well as removals.
- **F9**: The parent question is deleted from Open risks.
  - Notes for the plan writer now say the run files a board note in the `test-cut` project for `internal/driftcli`. The self-check confirmed that project exists.
  - Support-log change: Q6 is marked settled.
- Self-check: in the support log, the ledger entry for walkthrough 3 now notes F2's narrowing.

This round has no gate: the target is a decision record, and no test was added or changed, so no test was red-checked.

## Gate repair

The citation gate failed on three citations, and each one is corrected:

- `internal/driftengine/paths.go#metaDirFor` is now cited as `internal/driftengine#metaDirFor`.
- `internal/orchengine/usagelimit.go#recordUsageLimit` is now cited as `internal/orchengine#recordUsageLimit`.
  Both now use the directory form that `lym quarry glyphs` lists.
- F7's Constraints bullet cited `internal/testreach/testcounts.go`, a path that exists only in the `test-growth-guard` worktree.
  The bullet now names the `TestCounts` doc comment of that worktree's testreach package without a path citation.

## Self-check

- fix-consistency, LOW, support-log ledger line on bound-breaker 4 is stale after F7: fixed (ledger entry notes the replacement; walkthrough 3's entry likewise).
- fix-consistency, LOW, D1's heading and opening sentence still say only `cmd/lym` folds and every package goes through D2: fixed.
- fix-consistency, LOW, the new D5 Kept and D4 per-clause rules lacked a criterion: fixed (D5 criterion extended).
- fix-claims, MEDIUM, D2's `internal/orchengine` sentence denied that any test drives the watcher loop: fixed (the sentence now names the loop tests and why their rules stay).
- fix-claims, LOW, "`recordUsageLimit` ... over `State` alone" is imprecise: fixed (rewritten as reaching no hub, process or git).
- fix-proposal, MEDIUM, D7's "after the call's start" rejects a package measured in the call's first record: fixed ("at or after").
- fix-proposal and fix-way-forward (merged), MEDIUM, the root refusal cannot be held through the real mode: fixed (keeps `TestProbeMachine`'s `tier0` row).
- fix-proposal, MEDIUM, D4 both keeps the shared-release checks real and moves them to D2 rows: fixed (D2's shared-release family dropped).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
