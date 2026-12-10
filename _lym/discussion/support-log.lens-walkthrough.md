```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**Findings**

1. **MEDIUM. D4 and D7 contradict each other on adding runs, and D4's four flows cannot all start from the four-pair template.**
   - D4 says each flow copies one template "adding no run through fabric while it runs". D7 says "a test adds a pair only for a step whose effect needs a pair the template lacks."
   - Case: the batch flow. It needs three landing runs, a conflicting member, a parent moved mid-gate and a lock released mid-gate. That is four or more runs, and each landing consumes its run, so later steps need fresh runs.
   - The single-run flow is similar. Its four steps (lone landing, no-squash trailer merge, dirtied parent, relanded dropped commit) each consume a run, and no-squash is a different config than squash.
   - With one four-pair template and no adds, the later steps get no unlanded run to work on. Either D4 needs per-flow registered templates sized to their steps, or it must allow D7's adds.

2. **MEDIUM. D4 and D1 conflict: folding phases makes each flow longer, and the 6 s split then breaks "four flows".**
   - Case: the batch flow folds phases from `LandsABatch` (11.8 s alone in B07), `BatchMeetsAMovingParent` (3.9 s) and `BatchRecordsAndGuards` (7.9 s).
   - As one serial chain it would run well over 6 s alone. D1 then splits it into parallel flows.
   - D4's acceptance bullet still says "four queue flows pass… each over one template copy", which cannot then hold. The same chain already produced the 66.6 s `TestParentPush_FlowOverOneHub`.
   - The record needs to say that D1's split overrides D4's count, or set a phase budget per flow.

3. **MEDIUM. D4 cuts critical guards that D2's rule says to keep.**
   - D2 keeps one real-git step for each critical guard: wrong code merged, a landing lost or pushed behind origin, a restore that loses a file.
   - D4 keeps "parent lock released during the gate moves nothing" but cuts "owner changed during the gate moves nothing" from `BatchRecordsAndGuards`. Both guard against wrong code landing.
   - D4 also lists the failure-flow cases as accepted loss, including "a backstop that cannot write a landing ends before any merge" (a lost landing) and "skipped pushes write no ledger landing".
   - Run through D2's rule, these phases stay. Through D4's list, they go. The record does not reconcile the two.

4. **MEDIUM. D1's "6 s alone" bound is read in a way that does not measure "alone".**
   - D1 reads each test's time from its `--- PASS` line "in the same calls". Those calls run the whole package, 12 tests at a time under GOMAXPROCS=4, so a test's time is inflated by contention.
   - Case: in the baseline call, `TestFinalizeQueue_FailureFlow` read 16.6 s against 5.3 s alone in B07.
   - The end state either fails flows that meet the bound alone, or forces needless splits. D1 should name a `-run` call per test, or state the bound as read inside the package call.

5. **LOW. D3's bound claims more than D4 leaves.**
   - The bound says "the kept flows of D4 to D6 still run that code over real git".
   - Case: a leave-out cause such as `parentElsewhere` is extracted with tier0 rows, but D4 cuts every real-git leave-out step. The kept flows call the function but never take that branch over real git.
   - The bound should say the function is called by the kept flows, not that its branches run there.

6. **LOW. D7's stencil step starts from the wrong helper.**
   - `newQueueHub` seeds stencils with `stencilkit.Seed(t)` per test. It does not reconcile, and it does not go through `seedStencilCopies`.
   - The mechanism works if Plan replaces that call, but D7's rationale ("reconcile the stencil registry each on their own") and its fix name a different path than the one the queue tests take.

7. **LOW. D6's environment-variable fix only partly applies.**
   - Case: `TestHubEvents_WritingVerbsRecordOneEventEach` calls `t.Setenv(agentname.StrandNameEnv, "")`. That is a strand variable that lym owns.
   - Passing it to the spawned process works only if every verb in that test is spawned through `runLymVerb`. If any part runs in the test process, the fix does not cover it.
   - The record does not say which applies.

**Per decision**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | Baseline-style package call | Partly; see finding 4 |
| D2 | Owner-changed guard | Rule sound, but D4 contradicts it (finding 3) |
| D3 | `memberMayLand` cause extraction | Met, but the bound overclaims (finding 5) |
| D4 | Batch flow over the four-pair template | Not met as written (findings 1 and 2) |
| D5 | Parent push split into three flows over four-pair copies | Met |
| D6 | Hub events test made parallel | Met if the verbs are spawned (finding 7) |
| D7 | Queue stencil seeding | Met once Plan replaces `stencilkit.Seed` (finding 6) |
| D8 | Cap at the post-change call-site count | Met |
| D9 | The four tier2 tests | Met |
| D10 | Preamble edit over the peer's landing | Met |
| D11 | Task 1 measures its own git-process cut | Met; the package figures are only reachable in task 3, as stated |

**Tool calls**

1. A grep in `hubevents_integration_test.go` and `finalize_queue_integration_test.go` for `Setenv` and the stencil seeding. My context had not shown which variable the hub-events test sets or how the queue hub seeds stencils.
