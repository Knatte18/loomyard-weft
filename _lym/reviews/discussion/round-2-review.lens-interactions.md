```yaml
lens: interactions
outcome: reported
```

I reviewed the record through the interactions lens: pairs of decisions that act on the same state, each checked with the other in force. I made no tool calls; everything came from the inherited context.

**Pairs checked**
1. D4 peer-link/own-user merge × D6 count bound (`neither package's count rises past the merge base at any card gate`): **broken** (F-a).
2. D2 peer stay-here deletion × D5 deletion of `lymnet/farmcore` re-checks × D2's claim that `TestFarmBar` keeps the rendering: **broken** (F-b).
3. D2 scripted-table row drops × D4's rule that the live lease flow keeps its `noFarm` and listener rows of `fallbackCases()`: held. The two tests read disjoint rows (`tt.farm != nil` against `!noFarm && farm == nil` or `noFarm`) at `farmroute_integration_linux_test.go:351-354` and `farmrun_integration_linux_test.go:804-822`.
4. D4 merge × D3 rig (`newFarmRig` in the shared rig file): held, since each subtest builds its own rig.
5. D4 merge × D4 skip-prerequisite rule: held. `SkipInsideFarmRun` and `requireSubordinateIDs` move into the own-user subtest only.
6. D4 marker-keys rule × the merge: held, since both tests carry `//lym:only finalize` (`farmlink…:72`, `farmpeerlink…:61`).
7. D4 marker rule × the Added-after-Discussion entry (septim's tier1 farm-kit test): held. The entry keeps that test's `//lym:only` keys and skip prerequisites.
8. D4 tier0 folds into one table per concern × D6 count: held. A table loop counts once, so folding lowers the count.
9. D4 rule that a narrow tier1 test becomes a step of a kept flow × D6 count: held only when the step replaces the test one for one (−1 top-level, +1 `t.Run`). This is part of F-a.
10. D5 new `TestFarmPair` assertion × D6 count: held, since an assertion is no subtest call.
11. D2 new top-level `gatecore` test × Constraint `PATTERN-test-speed` / `gatecore` count: held. D2 requires `lym gate baseline raise`, and `gatecore` is outside D6's two packages.
12. D7 before call (before the first card) × D6 fold cards: held. The before figures are read before any card changes `gatecli`.
13. D7 merged-in tests × the Added-after-Discussion entry (septim lands first): held. D7 names the merged-in tests, and the D7 criterion skips the processes comparison then.
14. D1 criterion (top-level tests only) × the D6 gate (top-level plus subtests): held. The criterion is weaker, but "every gate passes" in the same bullet binds the stronger count.
15. D7 skipped-count statement × D4 skip-prerequisite moves: held. Skips are stated per call, and the moves narrow no step's prerequisites.
16. Open risks line × the Added-after-Discussion entry: **broken** (F-c).
17. D2 extraction bound ("changes no behaviour") × D3 rig: held. They touch production and test files respectively.
18. D5 `//testtiming:keep` rule × D6 report: held. The report lists kept tests apart, and D5 judges them like any other.

**Findings**

- **F-a — MEDIUM, design**, `_lym/discussion/decision-record.md:99-101` and `:163-165`
  - Summary: D4 merges `TestPeerLinkDecidesWhichRunsReachAFarm` and `TestAnOwnUserRunnerTakesRunsOverThePeerLink` into one top-level test of two subtests. That is 2 top-level before and 1 top-level plus 2 `t.Run` calls after, so the package count rises by one. D6's bound only makes a card that "adds a top-level test" delete what it folds, so it does not cover this. A merge card with no deletion of its own fails its test-count gate unless an earlier card already deleted tests.
  - Evidence: `internal/testreach/testcounts.go:18-21` (a count is top-level test functions plus subtest calls) and `:49`. Commit `ee8554667` says the same: "A count is a package's top-level test functions plus its subtest calls".
  - Fix: in D6, state the bound over the gate's own count (top-level tests plus subtest calls). Every card that adds a subtest or top-level test deletes in the same card at least as many tests as it adds, including the merge in D4. Alternatively, drop the merge, which shares no rig and saves no setup.

- **F-b — MEDIUM, design**, `_lym/discussion/decision-record.md:60-62`
  - Summary: D2 deletes the `stayWithNoFarm` subtests whose case a `TestChoosePeer` row holds. It says `TestFarmBar` keeps `gatecli`'s rendering of the peer bar, but `TestFarmBar` has rows only for `PeerNoneApproved` and `PeerSSHUnmatched`.
    - Deleting `PeersNoRecordApprovesAreNamed` is allowed because `TestChoosePeer`'s `ApprovedPeersOutsideTheListAreUnlisted` holds its `farmcore` case.
    - That subtest is the only test of `peerCause`'s `PeerUnlisted` rendering, the cause that names the unapproved peers Go fills in.
    - So the rendering goes untested, against D5's rule that a Go-filled value moves to a row.
  - Evidence:
    - `internal/gatecli/farmroute_test.go`: the `TestFarmBar` rows with `PeerNoneApproved` and `PeerSSHUnmatched`, near the end of its table.
    - `internal/gatecli/farmpeer.go:130-137`: the `PeerUnlisted` case.
    - `internal/gatecli/farmpeerlink_integration_linux_test.go:162-166`: `PeersNoRecordApprovesAreNamed`.
  - Fix: in D2's peer bullet, say that before a `stayWithNoFarm` subtest goes, `TestFarmBar` gains a row for its bar that asserts the Go-filled values. For `PeerUnlisted`, that is the unapproved peer names.

- **F-c — LOW, consistency**, `_lym/discussion/decision-record.md:220-225` (Open risks) and `_lym/discussion/support-log.md:70` (Q5)
  - Summary: The Added-after-Discussion entry "Order against farm-keep-runs-on-septim" says it "settles the Open risks line and Q5". The Open risks line still asks the parent to order the two runs, and Q5 is still marked open.
  - Evidence: `decision-record.md:191-195` and `:220-225`; `support-log.md:70`.
  - Fix: drop the Open risks line and mark Q5 resolved by that entry. The rubric's finding-class section says a settled Open risks line is fixed by dropping it.

**Tool calls:** none.
