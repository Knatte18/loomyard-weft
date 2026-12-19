```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: tracing the code that already writes or reads each state, file or invariant the record changes.

**Paths traced, per decision**

- D2 scripted rows: `runFallbackCase` is shared by `TestFallbacksOverAScriptedFarm` and `TestFarmLeaseFlowsOnOneLiveFarm`, and `fallbackCases()` feeds both. The live flow filters by `noFarm` and by `farm == nil`, so dropping scripted rows (`farm != nil`) leaves its table whole. **Survives.**
- D2 peer reasons: `choosePeerFarm` reads the machine's peer record, and `ChoosePeer` decides on that read. The subtests that go hand their case to `TestChoosePeer`, and `lymnet/` is untouched. **Survives.** Whether `TestFarmBar` holds the rendering is a claim, so it belongs to bound-breaker, not this lens.
- D3 farm helpers moving out of `farm_integration_linux_test.go`: their readers (`setGateKey`, `requireRefusal`, `freePort`, `waitFarmStatus`) are `pair_integration_linux_test.go`, `farmpeerlink_integration_linux_test.go` and the farm run files. All are Linux-only files of the same package, and the destination is Linux-only too. **Survives.**
- D3 `rig_test.go`, a support file with no test function: `testreach.countTests` counts no test there. **Survives.**
- D4 merge of the peer-link and own-user tests under `//lym:only finalize`: `only.go` reads the marker on the top-level test, and the merged test keeps `finalize`. **Survives.**
- D4 merge and narrow-to-step moves against the test-count gate: `checkTestCounts` gets its counts from `testreach.TestCounts`, which counts top-level tests plus subtest `Run` calls. Today the two tests are two top-level functions. Merged, they are one top-level function plus two `t.Run` calls, which is +1. **Breaks** (F-A below).
- D5 `TestFarmPair`'s `alice` assertion: `gate farm pair` calls `CheckFarmSSH`, then `choosePeerFarm`. Then `otherPeerLine` keeps `--ssh` whenever a chosen peer's destination differs. Next `resolveSSHTarget` refuses any user but the farm user. `writeMachineKey` and `ensureFarmToken` both run after that refusal. So `alice` is refused and no token file is written. **Survives.**
- D6 deletion card against the test-count gate: the baseline is the merge base's tree, and deletions only lower the count. **Survives.**
- D7 `latest` cost: `runReport` keeps the newest kept record's `PackageCosts` per package and tier, and stamps it `Measured = record.Start`. A read made right after the call gets that call's cost. **Survives.**
- D7 evidence: `tier_runs` carries `call_id`, `tier`, `host` and `start`, and `start` is the same instant as `measured`. `calls` carries `call_id` and `skipped`. **Survives.**
- D7's `tier: 1` key: it is the gate tier, whose `LYM_TEST_TIER` is `0-1`, so gatecli's tier0 tests join both measured calls alike. **Survives.**

**Findings**

- **F-A — MEDIUM, design, `_lym/discussion/decision-record.md:163`** (D6, with D4 at `:99-101`)
  - Summary: D6 keeps a card's count from rising only for "a card that adds a top-level test". The gate also counts subtest calls, so D4's merge fails its card's count gate, and D6 does not say so.
  - How the merge rises: it turns two top-level tests into one top-level test with two `t.Run` calls, a net +1.
  - What fails: a card whose merges outnumber what it deletes rises past the merge base and fails `checkTestCounts`. The card never "adds a top-level test", so D6's rule never tells it to delete anything.
  - Evidence: `internal/testreach/testcounts.go:17-21` and `:41-50` count top-level tests plus `Run` calls. `internal/gatecli/testcounts.go:27-55` fails a package whose `head` exceeds `base`. The commit message of `ee8554667` says "A count is a package's top-level test functions plus its subtest calls".
  - Fix: in D6, state the bound over the gate's count (top-level tests plus subtest calls). A card that merges tests or adds subtests deletes enough in the same card that the package's count does not rise. For example, the card that merges the peer-link and own-user tests also deletes the `stayWithNoFarm` subtests its `TestChoosePeer` rows cover. If it cannot, it states a `lym gate baseline raise` with its reason.

Tool calls: none. Throwaway repositories created: none.
