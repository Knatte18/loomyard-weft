```yaml
lens: walkthrough
outcome: reported
```

Task: the walkthrough lens. For each decision I traced one concrete case through its steps and checked the end state against the decision's own purpose.

**Decisions walked**
- D1, with the three `reportengine` cost tests folded into one `Compute` test over `fake_test.go`: purpose met, since no rule moves and the builders stay pure over the `Reader` seam.
- D2 (farm fallback), with the scripted row "a refused budget re-run that gets no local slots files no finding": purpose met. Its end runs through `rerunOnLocalSlots`, and none of `TestFarmRerunCause`, `TestFailOnCarriedToolSkips` or `TestFarmBar` holds it. The drop rule therefore keeps the row, and its order checks in `runFallbackCase` stay.
- D2 (peer stay-here), with the subtest `PeersNoRecordApprovesAreNamed`: purpose **not** met (finding 1).
- D3, moving the helpers of `farm_integration_linux_test.go` into the Linux-only `farmrun_integration_linux_test.go`: purpose met. No file outside the `_linux_test.go` files calls `setGateKey`, `requireRefusal`, `waitFarmStatus`, `freePort`, `captureStderr`, `endProcess` or `reflectingClient`, so the move breaks no build.
- D4, merging `TestPeerLinkDecidesWhichRunsReachAFarm` and `TestAnOwnUserRunnerTakesRunsOverThePeerLink` into one test of two subtests: marker and skip rules met. The card's own count gate is **not** met (finding 2).
- D5, the added `TestFarmPair` assertion `gate farm pair --ssh ssh://alice@127.0.0.1:1`: purpose met. The call runs `CheckFarmSSH`, then `choosePeerFarm` (which leaves `cfg.Farm.SSH` set), then `farmSetupPackages`, then `resolveSSHTarget`. That last step refuses because `target.user != lymdirs.FarmUserName`. The refusal comes before `writeMachineKey` and `ensureFarmToken`, so no token is written. A regression that refuses only root would fail the new assertion.
- D6, with a wording-pin deletion the report does not list as a candidate: the hand check is met. The count bound is not met for the D4 merge card (finding 2).
- D7, with a before call `lym gate test --tier 1 --no-carry --host local ./internal/gatecli`: purpose met.
  - The call's `tier_runs` entry carries `call_id`, `tier` and `host` (`report.go:420-433`).
  - In `package_costs`, `latest.measured` is that record's `Start` (`report.go:331`), so the same-second match holds.
  - The skipped count comes from the `calls` row of the same `call_id` (`report.go:397-401`).
- D8, with a comment that names a removed helper: purpose met.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md:60-62` (D2, peer stay-here reasons)
   - Summary: the subtest `PeersNoRecordApprovesAreNamed` may go, but its `gatecli` rendering is held by no other test.
   - How it runs: the subtest's case (record approves `rig`, `gate.farm.peers` = `[rig-absent]`) is held by the `TestChoosePeer` row `ApprovedPeersOutsideTheListAreUnlisted` (`lymnet/farmcore/peers_test.go`). So under D2 and D5 the subtest goes.
   - What is lost: D2 says `TestFarmBar` keeps "gatecli's rendering of the peer bar into its stay cause". `TestFarmBar` has rows only for `PeerNoneApproved` and `PeerSSHUnmatched` (`internal/gatecli/farmroute_test.go`, its last two rows). It has no `PeerUnlisted` row, so `peerCause`'s branch that names the unapproved peers (`internal/gatecli/farmpeer.go:130-137`) is left untested. That breaks the goal that no rule is left untested.
   - Fix: in D2, say that `TestFarmBar` gains a `PeerUnlisted` row asserting the unapproved peer names before `PeersNoRecordApprovesAreNamed` goes.

2. MEDIUM, design, `_lym/discussion/decision-record.md:163-165` (D6 count bound, with D4 lines 99-101)
   - Summary: the D4 merge card raises the test count by one, and D6's bound does not catch it.
   - How it runs: the gate counts top-level tests plus subtest calls (`internal/testreach/testcounts.go:17-21,41-50`; commit `ee8554667`). The merge turns 2 top-level tests into 1 top-level test plus 2 `t.Run` subtests: 2 → 3. A "narrow test becomes a step of a kept flow" move is at best even: −1 top-level, +1 `t.Run`.
   - What is lost: D6's bound covers only "a card that adds a top-level test". The merge card adds none, so nothing makes it delete anything. Unless an earlier card already deleted tests, it fails its own test-count gate (`internal/gatecli/testcounts.go:27-56`).
   - Fix: phrase D6's bound as the package's count of top-level tests plus subtests at each card gate, and have the merge card delete what keeps that count at or below the merge base. Or drop the merge: the two subtests share no rig, so it saves nothing.

No throwaway repository was created.

Tool calls:
- One grep for non-Linux callers of the farm helpers D3 moves; my context showed only where they are defined, not every caller.
