```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal points it builds and listed the goal points nothing builds.

**Decisions.** There is no plan and the record has no `Added after Discussion` entries. The goal points come from the board entry under `## Goal`:
- G1: a listener restart after a binary replace, or a farm redeploy, hands the run over or waits, within a bounded window. A build-id mismatch during a deploy resolves the same way.
- G2: under farm-first, tier0 goes to the farm whenever the farm has a free slot.
- G3: a run stays local only on a stated cause, and the chooser's empty-cause local pick is gone under farm-first.
- DW1: a tier1 test through the farm kit pins that a run started during a listener restart runs on the farm.
- DW2: a tier0 table row pins farm-first with a free slot.
- DW3: every gate passes.

**Per change:**
- C1, `lymnet/farmcore/route.go`: the `FarmFirst` and `Waited` facts, `FarmFirstWait` and the `holds` condition in `DecideRoute`. Builds G1.
- C2, `farmchoice.go`: the `waited` parameter of `decideRoute`, timing in `awaitPeers`, and `placeTier` passing 0. Builds G1.
- C3, `farmchoice.go` `peerFarms`: `asksForFarm` now includes farm-first, so the first dial after a restart counts as expected. Builds G1.
- C4, `farmchoice.go` `startPendingListener`: now acts for farm-first runs too. Builds G1.
- C5, `farmroute.go` `listenerLeaser.Farm`: a farm with `BuildDown` or `Down` set reads as a `*farmRefusal` dated from its connection. Builds G1's build-mismatch and deploy clause. It applies to every host setting, which the goal's G1 bullet does not limit to farm-first, so this is not unrequested scope.
- C6, `farmchoice.go`: `pendingFarm` extracted and used in `lostBriefly`. Forced by C7, which shares it.
- C7, `farmroute.go` `placeRun`: the `handedOver` retry when a farm-first attempt ran nothing. Builds G1, the withdrawn-lease case.
- C8, `farmchoice.go` `weighMachines`: `FarmFirst = e.farmFirst()`, so the tier0 exclusion is gone. Builds G2.
- C9, `farmchoice.go` `placed` and `localPickCause`: the farm-first local grant now records a cause. Builds G3.
- C10, docs (`farmdoc.go`, the `beamsetting.go` `GateHostFarmFirst` comment, doc comments in `farmroute.go` and `farmchoice.go`): forced by C1–C9.
- C11, tests:
  - `route_test.go` rows: G1.
  - `TestAwaitPeers` farm-first row: G1.
  - `TestPlaceTier_AcrossPeers` tier0 row: DW2 and G2.
  - `TestPlaced` farm-first row: G3.
  - The `TestFarmListenerLifeCycle` step `runOnTheFarmThroughAListenerRestart`: DW1.

**Per decision:**
- G1: C1, C2, C3, C4, C5, C7. Partly unbuilt: see findings 1 and 2.
- G2: C8.
- G3: C9.
- DW1: the C11 integration step.
- DW2: the C11 tier0 row.
- DW3: not shown in the diff. Gate state is a mechanical gate's subject, so I raise nothing on it.

No change traces to no decision, so there is no unrequested-scope finding.

**Findings**

1. MEDIUM, class `scope`. Location: `internal/gatecli/farmroute.go` `placeRun` / `runFarm`, the no-verdict rerun.
   G1 says a farm redeploy hands a run over or waits "rather than run it locally". The diff leaves unchanged the case of a run already on the farm when a deploy restarts the farm's server. That run ends with no verdict and still reruns once on this machine.
   The goal's Why counts 15 such local reruns. `summary.md` (Design decisions) says the no-verdict rerun "is unchanged: it still runs once on this machine". The `placeRun` retry (C7) handles only `end.fallback` attempts, which ran nothing, not no-verdict ones.
   Evidence: `lymnet/farmlisten/deploy.go:459-460`, whose cause reads "a deploy over SSH, which restarts its server"; `internal/gatecli/farmroute.go:438` ("An attempt with no verdict … is rerun once on this machine") and `:482-495`; `internal/gatecli/farmroute.go:316-329`.

2. MEDIUM, class `scope`. Location: `internal/gatecli/farmroute.go:121-122`. This overlaps the correctness lens; the handler should dedup.
   The deploy and update part of G1 is not built in practice. `markDown` and `markPeerDown` set `Down` on a connection that is already held, at deploy or update time. C5 dates the refusal from the connection's `Since`. On any connection older than `farmlisten.RedialGrace` (30s), `decideRoute` marks the refusal `RefusedPastGrace` at once. `DecideRoute` then counts the peer as unable, and a farm-first run goes local without waiting for the new build.
   Evidence: `lymnet/farmlisten/deploy.go:445-447` and `:476`; `lymnet/farmlisten/update.go:294-299`; `internal/gatecli/farmchoice.go:398`; `lymnet/farmcore/route.go:114-115`.

Tool calls:
1. `sed` of `lymnet/farmlisten/deploy.go:452-500` and a grep for no-verdict in `farmroute.go`. My context lacked whether a deploy restarts the farm's server under an active run, and where the no-verdict rerun sits.

I created no throwaway repositories.
