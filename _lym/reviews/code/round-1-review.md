---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabriccli/cli_test.go#TestCommand_CloneAndReconcileOverAClonedHub
    summary: The removed Reconcile_UnreachableBoardRemoteSkipsTheHeal step was the only test of runReconcile's healFields path, where a skipped heal is followed by a failing strict config load, and no test pins that path now.
    fix: "In internal/fabriccli/cli_test.go, add a last subtest to TestCommand_CloneAndReconcileOverAClonedHub, after ReconcileLeavesAMissingWarpBindingUnrecorded and after the F2 step. It removes configengine.ConfigFile(boardDir, \"fabric\") and configengine.ConfigFile(boardDir, \"board\"), then runs gitkit.MustRun git add -A and git commit in boardDir. It then points the board's origin at a path that does not exist (git remote set-url origin <t.TempDir()>/does-not-exist.git) and runs runFabric(t, primeCwd, \"reconcile\"). Assert a non-zero exit. Assert that envelope.RequireErr(t, output, \"\") carries a hub_config_detail containing \"fetching origin\". Assert that both config files are still absent. Being last, the step needs no restore. Update the test's doc comment to name the steps it now runs. Unverified: that the step fails once the healFields path in runReconcile (internal/fabriccli/fabric.go) stops carrying the detail."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/fabriccli/cli_test.go#TestCommand_CloneAndReconcileOverAClonedHub
    summary: The verb's non-zero exit when reconcileReport returns a failure is pinned by no test now that the hook rows and ReconcileReportsAFailedPairAsAFailure are gone. TestReconcileReport checks the returned error, not runReconcile's exit or envelope.
    fix: "In internal/fabriccli/cli_test.go, restore the writeFailingHook helper the diff deleted. Add a subtest to TestCommand_CloneAndReconcileOverAClonedHub after ReconcileLeavesAMissingWarpBindingUnrecorded. It removes configengine.ConfigFile(boardDir, \"landing\"), runs git commit -a --allow-empty and git push origin HEAD in boardDir, and writes a failing pre-receive hook into the board origin's hooks directory. The origin path comes from git remote get-url origin, as the deleted RejectedPushFailsTheHealedConfig row read it, and t.Cleanup removes the hook. Run runFabric(t, primeCwd, \"reconcile\"). Assert a non-zero exit, envelope.RequireErr(t, output, \"hub-wide config committed but push failed\"), a present \"pairs\" key, and a hub_config_detail holding the same text. Unverified: that the step fails once runReconcile prints the reconcileReport failure through okWithRecord."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabriccli/mergescenario_integration_test.go#TestCommand_MergeScenario
    summary: The removed MergeIn_* steps were the only test that merge-in prints the in-flight warning for state under the hub's own anchor. The tier0 rows cover websterInFlightWarnings over a constructed Location and writeMergeEnvelope with given warnings, but not the RunE glue that resolves loc() and passes the warnings on.
    fix: "In the MergeInConflictIsStagedAndConcluded step of TestCommand_MergeScenario, write websterengine.Dir(h.Location.AnchorPath())/state.json holding \"{}\\n\" before branchAtCurrentHEADCLI cuts flow-feature-weft. Commit it on h.PrimeRecords() with git add -A and git commit, as the deleted seedWebsterState helper did. Then assert that mergeInEnv.Raw[\"warnings\"] holds exactly one entry containing \"Webster is mid-run in this worktree\". The test file is package fabriccli_test, so the unexported websterInFlightWarning constant is out of reach and the fragment is the literal. Unverified: that the later steps, the up-to-date merge-in and the target-pair merges, tolerate the committed state, which they never check warnings on."
---

### [MEDIUM] The skipped heal's detail on a failing config load is now untested

**Location:** `internal/fabriccli/cli_test.go#TestCommand_CloneAndReconcileOverAClonedHub`

**Issue:** `runReconcile` builds `healFields` from `heal.outcome` and attaches it to the error envelope when `fabricengine.LoadConfig` or `top.Reconcile` fails (`internal/fabriccli/fabric.go:733-748`).
That path stays in the verb: `reconcileReport` never sees it.
The deleted hub-mutation step `Reconcile_UnreachableBoardRemoteSkipsTheHeal` asserted three things on it: a non-zero exit, a `hub_config_detail` naming the failed fetch, and the configs left absent.
`TestReconcileReport`'s `ASkippedHealReportsWhyAndFailsNothing` row covers only `reconcileReport`.
A search of every test for `hub_config_detail` finds it only in `verbdecisions_test.go`.
The board entry asks to keep every behaviour the old tests pinned covered at the cheapest tier that can show it, and no commit carries a `Loosened-Check:` trailer for this removal.
The path needs a strict config load over a real Bolt checkout, so tier1 is the cheapest tier.
One more reconcile on the clone test's existing hub adds no new hub.

### [MEDIUM] Reconcile's non-zero exit on a failed pair or board push is now untested

**Location:** `internal/fabriccli/cli_test.go#TestCommand_CloneAndReconcileOverAClonedHub`

**Issue:** `runReconcile` ends with `envelope, failure := reconcileReport(r, heal, boltDir); if failure != nil { return errWithRecordFields(...) }`.
`TestReconcileReport` pins the returned error, and `envelope_test.go` pins the failure envelope's shape.
No test pins the verb taking the failure branch.
If someone changed that line to `okWithRecord`, every remaining test would pass, and a failed board push would exit 0 with `ok: true`.
The deleted rows `RejectedCommitFailsTheHealedConfig` and `RejectedPushFailsTheHealedConfig` said that "the exit-code assertion is the point of these rows", and `ReconcileReportsAFailedPairAsAFailure` pinned the same exit for a failed pair.
A single push-rejection step on the clone test's hub restores that pin through the branch.
The pair-failure case reaches the same branch, so it needs no step of its own.

### [LOW] merge-in's warning wiring through the verb is untested

**Location:** `internal/fabriccli/mergescenario_integration_test.go#TestCommand_MergeScenario`

**Issue:** The merge-in `RunE` resolves `loc()`, asks `mergeInChecksInFlight`, calls `websterInFlightWarnings(loc())` and passes the result to `writeMergeEnvelope` (`internal/fabriccli/merge_verbs.go:154-160`).
Each of those three pieces has a tier0 row.
No test now runs the verb with implementer state present, so nothing pins the warnings reaching the printed envelope or `loc()` naming the anchor the state lives under.
Six tier1 steps pinned that before.
One assertion in the existing conflict flow restores it without another hub or merge.

## Rejected

- code-scope F2, one after run missing the 15 s target: the change description states the miss and the load beside it, and the board entry names 15 s as a target, not a bar. No change to the diff closes it.
- code-affected-set NIT, `reconcileReport`'s doc comment naming `Topology.Reconcile`: the paragraph moved unchanged from the inline comment the base held. The repository's surrounding doc comments name engine symbols the same way, and the rubric checks the repository's own convention.
- code-tests LOW, the `AFinishedWebsterRunIsNotInFlight` row duplicating `websterengine`'s `TestRunInFlight`: it is a row in one table, not a test of its own. It pins the composed function's no-warning path that replaced the tier1 `MergeIn_NoWarningsWhenWebsterDone` step.
- code-tests NIT, the template warning's expected path built through `configengine.ConfigFile`: that is configengine's path helper, not the logic under test. The warning's wording, which is what `reconcileReport` decides, is a literal.

## Notes

The production refactor keeps the old verb's behaviour.
The code-correctness lens traced each branch: a commit failure, a skipped heal with or without detail, a push only after a clean commit, a pair failure ahead of a heal failure, and the same fields on both paths.
`writeMergeEnvelope` writes once and returns one exit per path, and the merge switch calls `SetExit` once.
The tier0 tests pass: `lym gate test --tier 0 ./internal/fabriccli` reported 192 passed and 0 failed.
The change description reports two runs per tier on each side, and its test-function counts match the tree at base and head.
The `two-way` door and the `fabriccli` blast radius hold: the diff changes no record format or config meaning, deletes no data and pushes nothing.
