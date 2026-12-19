```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case and checked the end state against the decision's own purpose.

**Findings**

1. **MEDIUM — D9: the first tier2 run is refused, so one package never gets its report.**
   - Case: D9 writes every run to the one file `.scratch/test-redundancy-test-cut-landing-fabric.md`, one package per run. Suppose `landingshed` runs first with `-tags tier0,tier1`. That run creates the file with a `tier0,tier1` tags header.
   - Next, `pairteardown` runs with `-tags tier0,tier1,tier2`, as D9 requires, because `internal/pairteardown/teardown_integration_test.go` holds a tier2 test.
   - In `cmd/testtiming/redundancy.go` `runRedundancy`, the out file now exists and the target does not cover the whole module, so the run splices. `requireSameTags` then refuses the run before it measures anything.
   - End state: `pairteardown` gets no report and no `redundancy: &lt;pkg&gt;` line. That breaks D9's acceptance criterion and leaves D7 with no deletion list for that package.
   - Fix: use one `-out` file per package (for example `.scratch/test-redundancy-test-cut-landing-fabric-&lt;pkg&gt;.md`), or one tag set for every run.

2. **MEDIUM — D4 vs D6/D7: deleting the git closures breaks the tests D4 keeps.**
   - Case: D4 deletes `landingshed`'s git closures and keeps `fakeFixerSeats` as a standing fake "for its existing tests".
   - Those kept tests are in `fixerrun_test.go` and `finalize_gate_test.go`. The inventory says those same files build `newFinalizeGateFixture` and `newMergeInFixture`, whose git closures (`TaskHead`, `DirtyPaths`, `PushTask` and others) D4 deletes.
   - Deleting the closures stops the kept tests from compiling. Keeping the closures contradicts D4 and the acceptance criterion "no test file … declares a stand-in D4 removes".
   - The same conflict applies to `prreview_wait_test.go`: `waitWorld`'s git seams sit beside `fakePRSessions` and `fakePullRequestAPI`, which D4 keeps.
   - `test-cut-webster`'s D3 solved this with an exception: "except what a test kept as a standing fake builds on". This record needs the same carve-out, and the acceptance criterion must follow it.

3. **MEDIUM — D6 and the auto-mode assumption: the landingshed batch flow may not be buildable.**
   - Case: the batch-with-a-failing-member flow needs a second queue entry that counts as "live" (`PATTERN-landing`: the leader takes "live entries with no outcome"), on a `hubforge` hub with no second Finalize running.
   - The record assumes this works without checking it. The inventory shows the existing tests reach liveness only through `parentlock.Store` with an always-true `Alive`, and that stand-in is listed for replacement.
   - Nothing says which state makes a member live in a tier1 test: a process `parentlock.ProcessAlive` accepts, the test's own pid, or something else.
   - If no real state can produce a live member, the bisection step cannot be reached. Bisection is then held by nothing, because D7 deletes the narrow batch tests once a "flow covers" them.
   - This is a deferred research question under the rubric. Settle the liveness source now, or make the queue choices D2 rows and drop the batch step from D6.

4. **LOW — D5: the reason given for gitrepo's external rig is wrong, and the internal tests lose their builders.**
   - D5 puts `gitrepo`'s rig in `gitrepo_test` "since `internal/hubforge` imports … `gitrepo`". But that rig builds scratch repositories and never imports `hubforge`, so the cycle doesn't apply.
   - Eight `package gitrepo` internal test files exist. `gitrepo_test.go`, which declares `newRepo`, `commitAll` and `runGit`, is one of them.
   - The new tier0 rows for unexported functions (`resolvePushDestination` and the classifiers) are internal tests. Any internal tier1 test that stays loses `newRepo` once the builders move to an external rig.
   - The decision needs to say which builders stay internal, or why every internal tier1 test goes.

5. **LOW — D8: two packages lack a tier1 baseline, and the record doesn't name the before case for them.**
   - Case: the before figure for `landingshed` comes from a whole-package tier1 call, which runs only its handful of tier1 tests. That works.
   - `lym gate report` shows no tier1 baseline for `landingshed` or `pairteardown`, and the record says so only in the support log.
   - So the gate judges tier1 against the tier2 baseline, as webster's D9 noted. A new broad flow that adds git calls will show as a rise against a tier2 figure that is not comparable.
   - This is minor, because D8 already names `lym gate baseline raise` for a cost finding.

**Decisions walked**

| Decision | Case used | Purpose met? |
|---|---|---|
| D1 | `fabriccore`'s `TestDropLocalActsOn_CountErrorIsReturned` folds into its table as a row; count falls, rule still held | yes |
| D2 | the fix-cap choice moves to `landingcore`; Finalize hands the read facts and acts on the answer | yes, but wiring tests depend on the D4 carve-out (finding 2) |
| D3 | the `resolvePushDestination` choice over config values becomes a tier0 row | yes; open risk on `fixture-pair-add-followup-603b7a` is noted |
| D4 | a `fakeFixerSeats` test on `newFinalizeGateFixture` closures | broken (finding 2) |
| D5 | the `gitrepo` rig | rationale wrong (finding 4); the others hold |
| D6 | the landingshed batch flow with a failing member | unverified (finding 3); the other flows hold |
| D7 | builder cap for `landingshed` after the cut, counting `hubforge` call sites | yes |
| D8 | before figure for `landingshed`'s tier1 tests | yes, weak baseline (finding 5) |
| D9 | `landingshed` run, then `pairteardown` run into the same file | broken (finding 1) |
| D10 | `landingcore` leaf test plus its section in the leaf-packages background | yes |
| D11 | `fakeSubstrates` row marked done in `loom-landing.md` | yes |

**Tool calls**
1. A grep of the `-out`, splice and `requireSameTags` sites in `cmd/testtiming`. My context lacked how a `-pkg` run treats an existing out file.
2. A grep for liveness in `finalize_queue.go` and `finalize_batch.go` (no hits). My context lacked how a queue member counts as live.
3. A read of the splice branch in `runRedundancy`, plus greps for `Alive` sites in `landingshed` and for tier2 files in the four packages. Together these confirmed the refusal happens before measuring and that `pairteardown` holds a tier2 test.
