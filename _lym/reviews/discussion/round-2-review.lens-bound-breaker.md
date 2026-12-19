```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each bound and claim in the round-2 decision record, held or broken.

**Claims attacked**
1. D2: "`TestFarmBar` … keeps, at `tier0`, `gatecli`'s rendering of the peer bar into its stay cause." **Broken.**
2. D6: "A card that adds a top-level test … deletes in the same card the tests it folds, so neither package's count rises past the merge base at any card gate." **Broken.**
3. D4: the merge of `TestPeerLinkDecidesWhichRunsReachAFarm` and `TestAnOwnUserRunnerTakesRunsOverThePeerLink` into one top-level test of two subtests is count-neutral or a cut. **Broken** (same counterexample as claim 2).
4. D7 / Constraints: "`internal/reportengine` holds no `tier1` test before or after, so its `tier1` figures are stated as none." **Broken** in its premise, though the stated figure comes out the same.
5. D2: the scripted rows assert effect order: lease released before the local attempt, one slot held, records and placements after. **Held.** `runFallbackCase` checks these on every row (`farmroute_integration_linux_test.go` 400-414, 515-527, 590-605).
6. D2: the listed paths and budget re-run ends match the code. **Held.** The re-run closure in `farmroute.go:591-616` and `rerunOnLocalSlots` 621-656 give the farm refusal, no-verdict, no-slots, start-refused and build-failed ends; the crash path goes through `rerunAfterFarm` 918; the moved skip through `runSkippedHere` 815; kept-off through `rerunOnPeer` 548.
7. D2 peer subtests go only where a `TestChoosePeer` row holds the case. **Held** for:
   - none approved: `peers.go:96-98`, and the row `NoApprovedEntryIsNoneApproved`
   - unlisted: row `ApprovedPeersOutsideTheListAreUnlisted`
   - unmatched SSH with 0 or 2 matches: `peers.go:115-117` and the row for two matches
8. D4: the live lease flow keeps its `noFarm` and listener rows when the scripted rows change. **Held.** Both readers filter one slice (`farmrun_integration_linux_test.go:804-821`, `farmroute_integration_linux_test.go:351-354`).
9. D4: the own-user prerequisites gate only their own subtest. **Held.** `SkipInsideFarmRun` and `requireSubordinateIDs` are per-test calls (`farmlink_integration_linux_test.go:74-77`).
10. D4: `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` is unmarked. **Held** (`farmattempt_integration_linux_test.go:68`).
11. D5: the non-farm-user refusal leaves no token file. **Held.** `resolveSSHTarget` refuses before `writeMachineKey` and `ensureFarmToken` (`pair.go:236-249`, `farmssh.go:147-151`). One `target.user != lymdirs.FarmUserName` branch serves root and alice, so only the new alice assertion catches a regression to a root-only check.
12. D6: neither package holds a `tier2` test. **Held.** The only `Require(t, 2)` is inside a fixture string (`scope_test.go:26`).
13. D7: the evidence chain (`tier_runs.call_id`, `latest.measured` equal to the record start, `calls.skipped`) exists. **Held** (`report.go:331`, 423, 398-400).

**Findings**

- **MEDIUM, design, `_lym/discussion/decision-record.md:62`**
  - Summary: D2 says `TestFarmBar` keeps `gatecli`'s rendering of the peer bar, but its only peer rows are `PeerNoneApproved` and `PeerSSHUnmatched`. Under D2's own deletion rule, the subtest `PeersNoRecordApprovesAreNamed` goes, because `TestChoosePeer`'s `ApprovedPeersOutsideTheListAreUnlisted` holds its farmcore case. That leaves `peerCause`'s `PeerUnlisted` rendering untested at every tier. This is the cause naming the unapproved peers Go fills in, which D5 says moves to a row.
  - Counterexample: break `farmpeer.go:130-137` so it drops `choice.Unapproved` from the cause; no kept test fails.
  - Evidence: `internal/gatecli/farmroute_test.go:151-154` (the two peer rows); `internal/gatecli/farmpeer.go:130-137`; `internal/gatecli/farmpeerlink_integration_linux_test.go:163-167`; `lymnet/farmcore/peers.go:115-138`.
  - Fix: in D2's peer bullet, `TestFarmBar` gains a `PeerUnlisted` row that asserts the unapproved names before that subtest goes.

- **MEDIUM, design, `_lym/discussion/decision-record.md:163`**
  - Summary: D6's count bound speaks only of top-level tests, but the gate counts top-level tests plus subtest calls.
  - Counterexample: D4's merge of the peer-link and own-user tests removes 2 top-level tests and adds 1 top-level and 2 `t.Run` calls, a net +1. That card adds no top-level test, so D6 asks it to delete nothing, and its test-count gate fails unless an earlier card cut `gatecli`. A narrow test turned into a `t.Run` flow step is net 0, so it gives no room either.
  - Evidence: `internal/testreach/testcounts.go:17-21`, 49-73; commit `ee8554667` message ("A count is a package's top-level test functions plus its subtest calls"); `internal/gatecli/testcounts.go:35-38`.
  - Fix: D6 states the bound over the gate's count (top-level tests plus subtest calls). A card whose merges or step moves raise that count deletes enough tests in the same card to keep it at or below the merge base, or D4 drops the merge, which shares no rig and saves nothing.

- **LOW, consistency, `_lym/discussion/decision-record.md:181`**
  - Summary: D7 treats `--tier 1` as running only `tier1` tests, but the hub's gate tier 1 runs `LYM_TEST_TIER: 0-1`, so its tier 1 runs `internal/reportengine`'s `tier0` tests too. Its reason for stating `internal/reportengine`'s figures as none ("holds no `tier1` test") is therefore false. The same tier holds `internal/gatecli`'s `tier0` tests, so its figures include them.
  - Evidence: `lym config gate --print`, tiers lines 17-21; `lym gate report` `package_costs` shows a tier 2 row for `internal/reportengine`.
  - Fix: D7 says gate tier 1 runs `tier0` and `tier1` tests. It either measures `internal/reportengine` with the same call or states its figures as zero processes, giving that reason.

Tool calls:
- Read `ChoosePeer` in `lymnet/farmcore/peers.go`, to confirm which bar each `stayWithNoFarm` subtest's facts produce; the manifest held only its tests.

No throwaway repository created.
