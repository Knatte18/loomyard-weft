```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each name, output or behaviour the diff changes, I looked for the callers, tests, docs and fixtures that read it.

**Per change: what reads it, and whether it is covered**

- **Renamed or deleted tests.** `TestFinalizeQueue_*`, `TestFinalize_IndexRowOverRealParents`, `TestAwait_Parked*`, `TestBrokerRunCmd_*`, `TestSeedAndCommitBootstrap_*`, `TestPusherDeps_BoardPush*`, `TestPusherVerbDeps_Guard*`, `TestLoomResumeReconcilesThenRefusesWithoutLiveDriver`, `TestParentPush_ABeamMembers*`.
  - No Go code or non-docs file still names them.
  - `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:259` and `docs/research/speed/test-speed-deep-analysis-2026-12-10/{tests.tsv,report.md,git-processes.tsv}` name the old tests. These are measurement reports, which the prose rule exempts. Covered.
- **Removed helpers.** `runResumeNamesUnreplaceableStrand`, `runStartBesideRunsStrand`, `awaitRecaptureSteps`, `integrationDriverShuttleConfig`, `verbsDriverBootstrapSlug`/`Registration` and the `flow*Slug` constants for blocked, runs, burler, harvest, rerun and gate.
  - Nothing references them any more. Covered.
- **`lintCommitAll`.** The test-tiers step no longer calls it, but two other calls remain (`lintfamily_integration_test.go:78`, `:143`). No orphan. Covered.
- **Pair slugs `dependency` and `paused` dropped from the reads flow.** No `readsfamily_*` file still names them. Covered.
- **The note filer moved to the serial records test.** The doc of `TestRecordsFamily_PairHubSeamsWriteTheirRecords` (`recordsfamily_pairhub_test.go:31-35`) no longer names the note filer, and the file header was updated. Covered.
- **The stand-in scenarios now share one pair.**
  - Each of `runBurlerReviewAttach`, `runLeadSeatHarvest`, `runLeadSeatRerun` and `runGateReprompt` still calls `registerPairTeardown` (`smoke_attachprobe_test.go:174,314,406`, `smoke_gate_test.go:120`). That is safe, since the four run one after another.
  - The headers of `smoke_attachprobe_test.go:20`, `smoke_gate_test.go` and `smoke_test.go` were updated. Covered.
- **`driverShuttleConfig` now also sets the poll cadence**, and its template is now shared with the driver-bootstrap test. The doc and the code no longer match: see finding 1.
- **The two parked-run tests merged into one.** The header of `aheadawait_integration_test.go` still speaks of several parked-run tests: see finding 2.
- **The bad-reed-pair second start was dropped**, with a new comment in its place. The comment's claim may not hold: see finding 3.
- **Commit trailers.** Both `Loosened-Check:` trailers name the test they loosen, the dropped check, and a check that is said to still cover it. No `Pattern-Departure:` or `Root-Cause:` trailer is in the range. The directive declares no PATTERN changes, and the diff does not touch `PATTERN.md` or `pattern/`. Covered.
- **Rules.** The diff touches only `_test.go` files under `internal/loomcli`. Each new test keeps its `tiergate.Require` at the top, and every serial test says why it is serial. I found no breach of PATTERN-test-isolation or PATTERN-test-speed.

**Findings**

1. **LOW, consistency, `internal/loomcli/smoke_driverstrand_test.go:98-118`.**
   The doc of `driverShuttleConfig` says the substring is checked before it is replaced, "so a template drift fails here". That is true only for `startup_timeout_s: 90`.
   The new `liveness_every_n_polls: 10 ` replacement at line 118 is never checked. If the shipped template drifts, the replacement does nothing, and both template users quietly return to the slow probe cadence. Those users are `TestSmokeDriverStrand_*` and, after this diff, `TestIntegrationDriverBootstrap_*` too.
   Fix: check that the liveness substring is present before replacing it, the same way the timeout is checked, or narrow the doc's claim to the timeout alone.
   Evidence: `smoke_driverstrand_test.go:112-118` (the code) and the diff's added doc lines 106-109.

2. **NIT, consistency, `internal/loomcli/aheadawait_integration_test.go:8`.**
   The header still says "the goto cases of a parked run, which the parked-run tests drive". The two parked-run tests are now the single `TestAwait_ParkedRunGotoLeavesItPausedThenMergesTheParentOnceItsDependencyLands`.
   Fix: name the one parked-run test.
   Evidence: `aheadawait_integration_test.go:8` and `parkedrun_integration_test.go:162-170` in the diff.

3. **LOW, consistency, `internal/loomcli/smoke_prebootstrap_integration_test.go:312`.**
   The added comment says "The later starts over an existing status file also refuse at reed Up".
   The only later start is in the re-seeded arras subtest. That subtest calls `dropStatus(t)` before it starts, and it asserts only `code != 1`, not the stamp or that nothing spawned (`smoke_prebootstrap_integration_test.go:330-345`). So the comment, like the first `Loosened-Check:` trailer, claims coverage that no remaining start provides.
   Fix: drop the claim, or keep the second `requireStartRefusedAtReedUp(t)` call.
   Evidence: the diff hunk at `smoke_prebootstrap_integration_test.go:309-316`, and lines 330-345 read above.

I made no throwaway repositories.

Tool calls:
1. A repository-wide grep for the removed and renamed test and helper names, plus `lintCommitAll`'s remaining callers: the manifest held no search for references outside the diff.
2. A grep for teardown calls and doc lines in the stand-in scenario functions, and for the parked-test and poll mentions: the scenario bodies were outside the diff.
3. The doc of `TestRecordsFamily_PairHubSeamsWriteTheirRecords`, a search for non-Go baseline files naming the tests, and a search for stale pair slugs in the reads files: none of these were in context.
