```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each claim and bound in the decision record.

**Claims attacked**

| Claim | Result |
|---|---|
| D4: a mixed result's rerun keeps the first run's budget findings, so a flaky pass leaves a budget-only result | broken |
| D4 Bound: a budget-only result is never rerun at any site that reads `verifytree.Result` | broken across resume, via the verified-tree record |
| D4: callers branch on the budget-only flag "the way" they branch on `Unjudged()` | broken for mixed results: the flag is not set on them |
| D3: a killed re-run leaves the first measurement standing; rationale says one measurement is not stable enough to fail on | broken: noise-killed re-runs fail on one measurement |
| D3: the re-run holds the farm lease until it ends | held: `runFarm` releases through a deferred `OnceFunc` (`farmroute.go:113-118`), so it can hold the lease longer |
| D3: no environment rerun or farm fallback for the re-run | held as a statement |
| D3: touched set at the batch chain gate | held: the chain gate runs detached in the leader's worktree at a chain commit built on the parent head, and the give-up covers it (`finalize_batch.go:253-283`) |
| D4: queue-batch give-up, "each run lands alone" | held loosely: `leadBatch` returning false sends only the leader to `mergeAndGate` (`finalize.go:661-686`). Later members may batch again with the culprit, and each give-up costs one chain gate. It is bounded, so no finding. |
| D5: only an un-narrowed `finalize` call reports droppable | held: `finalize.go:1340-1348` |
| D5/D3: a narrowed call cannot charge from a partial measurement | held: watch skips and `//lym:only` holds only lower the measured time, so they let packages through and never charge one wrongly |
| D6: an older `lym` names a reconcile that removes the key | not re-attacked; the pin is cited |
| Constraint `PATTERN-gate-slot`: the re-run adds no slot holder | held |

**Findings**

1. **BLOCKING, design.** `_lym/discussion/decision-record.md:86-89,100-102`
   - Summary: the only mechanism D4 names is a budget-only flag. A mixed first result (budget finding plus test failure) is not budget-only, so callers have no flag to carry after a rerun pass. The landing rerun's pass then clears the budget finding, which is the F2 hole again.
   - Counterexample: the landing rerun runs `gateslot.FailedTestsCall`, a separate `lym gate test --tier N &lt;pkgs&gt; -run ^(...)$` call with no gate key (`internal/gateslot/tiers.go:590-598`). Its log holds no budget line, and `rerunTestFailure` returns `second` (Passed) as the judged result (`internal/landingshed/verifygate.go:408-416`, then `verdict` at `:364-371`). Webster (`websterengine/verifygate.go:593-604`) and Weaver (`weaverengine/verify.go:172-175`) also return a pass on the rerun's status.
   - Fix: name a field on `verifytree.Result` that the first run sets whenever any budget finding is present, mixed or not. State that every rerunning caller turns a rerun pass of such a first result into a budget-only result built from the first run's log.

2. **BLOCKING, design.** `_lym/discussion/decision-record.md:100-101`
   - Summary: at Webster's end gate and Weaver's plan-level verify, the whole rerun of a mixed result reruns the same command. A pass writes the verified-tree record for HEAD's tree, so the halt D4 asks for is cleared by `lym loom resume`, which then skips.
   - Counterexample: `Verify` writes `withPass(command, ...)` on a pass (`internal/verifytree/verify.go:499-500`). A later call of the same command on the same tree returns `StatusSkipped` (`verify.go:388`), and Webster and Weaver treat Skipped as a pass (`websterengine/verifygate.go:568-569`, `weaverengine/verify.go:126-128`). The landing site is not exposed, because its rerun command differs from the gate command.
   - Fix: D4 states that a rerun pass of a result that held budget findings writes no verified-tree record, or that the record is not written while budget findings stand.

3. **MEDIUM, design.** `_lym/discussion/decision-record.md:61,65`
   - Summary: a re-run stopped by a shortage, a runner crash or memory pressure counts as killed, and the first measurement stands and fails the gate. D4 then halts with the way forward "cut the package's tests". So the cases most likely caused by machine load fail on the single measurement D3's own rationale (`:75`) calls not stable enough to fail on, and the halt names a fix that does not apply.
   - Evidence: these are the exact stop classes that `retryTier` and `farmRerunCause` treat as "judges no code" (`internal/gatecli/farmroute.go:155-170`, `tierrun.go:546-560`).
   - Fix: a killed re-run leaves the package unjudged (a notice, no failure), or the finding uses the unjudged way forward (resume and rerun) instead of "cut tests".

**Tool calls**
- Grep of `FailedTestsCall` plus `leadBatch` callers: my context did not show what command the landing flaky rerun runs, or what happens when the batch gives up.
- Read of `finalize.go:645-690` and `gateChainCommit`: my context lacked the leader's fallback path and which worktree the chain gate measures.

No throwaway repositories were created.
