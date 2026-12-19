---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:affected-set
    location: _lym/plan/02-landingcore-finalize-steps.md#Edit
    summary: "Card 2 makes the six ending helpers of stuck.go take a Stop. That changes their parameters at 171 call sites in 15 files, yet the card lists the helpers as plain Edit targets with no re-sign arrow and its ImpactSummary says the signatures are unchanged. The callers in autorun.go, beamdescribe.go, straylymdirs.go, landingrecord.go, fixerrun.go and finalize_pr.go are in no card, and those cards 3 to 7 hold come after card 2, so card 2 cannot build at its own gate."
    fix: "In card 2, keep the six helpers' signatures. Drop the Edit targets `internal/landingshed#halt`, `#stuck`, `#fail`, `#landingHalt`, `#lockEnding` and `#gateEnding`, and add the Create target `plan:internal/landingshed#stopEnding` -> `func stopEnding(ctx context.Context, producer string, s landingcore.Stop) *ending`. Rewrite the Intent's Stop bullet: `stopEnding` in `stuck.go` maps a Stop onto `halt`, `stuck`, `fail` or `landingHalt` by its kind, adds no wording, and each moved choice's caller hands it the core's Stop; the helpers and every caller outside the moved functions stay as they are. The ImpactSummary's unchanged-signatures claim then holds. Checked with `lym loom validate-plan --overlay` together with F3's and F8's target changes: no new blocking finding."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/18-gitrepo-rig-flows.md#Create
    summary: "Cards 8, 14, 16 and 18 create tier1 flow tests but name only `broadrig_test.go`, which each calls an untagged support file. Under PATTERN-test-speed a support file holds no test function. In card 18 the rig is package gitrepo and the flows are gitrepo_test, so the flows cannot share the rig's file at all."
    fix: "Add one flow file to each card's Create list, with an Intent line naming its tier. Card 8: `internal/landingshed/localflow_integration_test.go`, tier1, package `landingshed_test`, holding `TestFinalize_LandsALocalLandingAlone`. Card 14: `internal/fabriccli/pairlife_integration_test.go`, tier1, package `fabriccli_test`, holding `TestCommand_PairLifeFlow`. Card 16: `internal/pairteardown/endedpair_integration_test.go`, tier1, package `pairteardown_test` with `!windows`, holding `TestTeardown_EndedPairFlow`. Card 18: `internal/gitrepo/flows_integration_test.go`, tier1, package `gitrepo_test`, holding the five flows. Each `broadrig_test.go` stays an untagged support file. Checked with `lym loom validate-plan --overlay`: no new blocking finding once each Intent line names the file and `tier1`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/18-gitrepo-rig-flows.md#Intent
    summary: "Card 18 folds retry into TestPushAndFetchFlow of the external package gitrepo_test, and card 23 deletes the per-operation tests the flows hold. The retry's test, pushretry_integration_test.go, is in package gitrepo and sets the unexported `repo.pushSleep` and reads `pushMaxAttempts`. An external flow cannot reach either, so its retry step would wait out the production backoff, which PATTERN-test-speed forbids, or would assert no attempt count."
    fix: "In card 18, take retry out of TestPushAndFetchFlow's step list and say that the retry is held by `internal/gitrepo/pushretry_integration_test.go`. That file stays in package gitrepo for the unexported `pushSleep` and `pushMaxAttempts`. In card 23 step 1, keep `pushretry_integration_test.go`; step 3 still moves its `newRefusingRemoteClone` builder onto the rig. Unverified: whether any other package-gitrepo tier1 test the flows fold reaches an unexported member; `gogit_test.go` is the only other one, and D6 keeps it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/22-fabriccli-cut.md#Intent
    summary: "Card 22 step 2 gives the fabric, board and lock seams of anchorFake one benign answer each and says no row sets them otherwise. Kept TestChangeAnchor rows over the relay and dobbies need other answers to make their checks: TheRelayDoesNotStartAfterAFailedMove sets applyErr, TheChangeRecordStands needs a standing record, and TheParentLockFailsBeforeTheDobbiesEnd sets lockErr (anchor_test.go:804-825). With benign answers alone, those rows lose the failures they assert on."
    fix: "Rewrite card 22 step 2 as follows. The fabric, board and lock seams stay for the kept rows over reed, dobbies, hibernation, relay and gates. Each answers benignly by default, but a kept row may still set the failure or standing record its check needs: applyErr, finishErr, lockErr, endErr or recordFound, as those rows do today. Step 6's inventory row then says so. Before the cut, read each kept row of `TestChangeAnchor` (internal/fabriccli/anchor_test.go:278-889) and confirm that every check still holds with the seams it keeps. Unverified: the full list of kept rows that set a fabric, board or lock answer. Only the rows at anchor_test.go:601-628 and 804-825 were read."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/20-landingshed-cut.md#Intent
    summary: "Card 20 step 3 deletes the always-alive parentlock.Store of newTestDeps, and step 6 says that store is kept only for the named tests of step 2. Step 2 keeps files that build on newTestDeps: finalize_test.go (17 calls), finalize_gate_test.go (3), finalize_handoff_test.go, finalize_pr_test.go and verifygate_integration_test.go. The card says neither what lock store those tests get nor that their checks still hold."
    fix: "In card 20 step 3, drop the always-alive `parentlock.Store` of `newTestDeps` (internal/landingshed/publish_test.go:92) from the deleted stand-ins. It stays under `newTestDeps`, for the kept tests of step 2 alone, as D4 keeps a removed stand-in that a kept wiring test builds on. Step 6's inventory row for it names those kept test files. Step 3 still deletes `newTestDeps`'s other users among the deleted tests."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/13-fabriccore-anchor-remove-rules.md#Intent
    summary: "Card 22 deletes TestRemover, saying card 13's RemoveRequest rows and the pair-life flow hold its rules. Card 13's RemoveRequest leaves out three choices of remover.run (remove.go:68-87): a gone worktree reads as unreachable with no reconcile, a reconcile error refuses with its rerun, and a failed local-board read refuses. TestRemover's rows GoneWorktreeWithAForeignLocalOwnerRunsNoReconcileAndTheLocalRequest, GoneWorktreeWithNeitherReadingRunsNoReconcileAndTheOrdinaryRequest and ReconcileErrorRefusesWithNoTeardown (remove_test.go:256-289) hold them."
    fix: "In card 13, extend the RemoveRequest bullet. RemoveRequest becomes staged over remover.run's reads: a gone task worktree asks no reconcile and reads as unreachable; an unreachable report asks the local reading; a reconcile or local-reading error is refused with its `lym fabric remove <slug>` rerun, in its words. TestRemoveVerdict's table gains a row for each. Card 22 step 1 then names those rows as where TestRemover's gone-worktree and reconcile-error rows go."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/14-fabriccli-rig-flows.md#Intent
    summary: "Card 22 deletes TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes, saying TestCommand_Anchor holds it, but card 14 gives the anchor flow one landing-queue mark step. The test runs six parent shapes (anchorqueue_integration_test.go:31-60): the parent does not hold the marked commits, no upstream, a pruned tracking ref, missing commits, pushes skipped, and an unwritable ledger. One step holds at most one of them."
    fix: "In card 14, have the TestCommand_Anchor step for the landing-queue mark name each shape the step reaches through the verb. In card 22 step 1, delete `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes` only when every one of its six shapes is such a step; otherwise keep it, a tier1 test of a destructive-adjacent backstop whose rows no core row holds."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/21-pairteardown-cut.md#Edit
    summary: "PATTERN backgrounds name tests the cut cards delete as the tests that hold their rules. pattern/PATTERN-run-fsm.md:21 names TestReadRun and :70 names TestPushRun_HandsOverOnATakeover, both deleted by card 21. pattern/PATTERN-tent-git-writes.md:172 names TestMergeTree_InsideATentLeavesTheStoreUnchanged, which card 23 folds. No card lists either background."
    fix: "Add `pattern/PATTERN-run-fsm.md` to card 21's Edit list. Its step 7 then renames the two holders to the `TestTeardownRules` row or `TestTeardown_EndedPairFlow` step that replaces each test. Add `pattern/PATTERN-tent-git-writes.md` to card 23's Edit list; its step 6 renames the holder at line 172 to the `TestLocalWritesFlow` step that holds the merge-tree check. Line 116's `TestOwnBranchPlumbing` stays as F9 keeps it. Checked with `lym loom validate-plan --overlay` together with F1's and F2's changes: no new blocking finding."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/23-gitrepo-cut.md#Intent
    summary: "This branch lacks 7fb00112a, which changes push_test.go's import block and TestPush, TestPush_AFailedRecordAfterALandedTransferStillSucceeds in push_destination_integration_test.go, TestOwnBranchPlumbing, and moveTrackingRef right after its keepNewer block. Card 23 step 3 rewrites the builders of push_test.go and push_destination_integration_test.go, and step 1 folds those push tests once that commit merges. That merge comes only at Finalize, after card 23. Card 17 rewrites moveTrackingRef's switch next to the in-process write the commit inserts. Both edits invite conflicts at Finalize's merge-in."
    fix: "In card 23 step 1, replace the sentence on the push tests 7fb00112a added or changed with this: `TestPush`, `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` and `TestOwnBranchPlumbing` stay as they are, since 7fb00112a reaches the branch only at Finalize. In step 3, leave `push_test.go`'s import block and its builders, and `featureClone` in `push_destination_integration_test.go`, in place; their callers outside those files move onto the rig. In card 17's Intent, write chooseTrackingRefMove's call so that `moveTrackingRef`'s lines from the keepNewer block's close to its last `runChecked` stay byte for byte, as `git show 7fb00112a -- internal/gitrepo/pushdestination.go` shows the commit inserting there."
  - id: F10
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/20-landingshed-cut.md#Intent
    summary: "The cut cards 20 to 23 delete or empty test files without listing each test a file holds and where it goes. They leave that to the redundancy report and to a `## Deleted tests` record written at run time. The rubric asks a deleting card to list every test of the file. The decision record (D7, D9) and the board entry send deletion through the report, one card per package and never one card per test, so the card cannot list them before card 19 runs."
    fix: "For the parent to choose. (a) Accept that each cut card's per-file accounting is produced at run time from the report, in the figures file's `## Deleted tests`, as D7 and D9 set; no card changes. (b) Require each cut card to list, from the code now, every test of each file it may delete with its destination row, flow step, kept test or reason; the report then only confirms the list."
  - id: F11
    severity: LOW
    class: decision
    origin: handler
    location: _lym/plan/20-landingshed-cut.md#Intent
    summary: "Cards 20 to 23 each run their package's redundancy report again as the proof that no rule was left untested (card 20 step 8, card 21 step 8, card 22 step 7, card 23 step 6), as the overview's deletion decision says. D9 sets one run per package, all of them in one early card. The second run of each package departs from D9."
    fix: "For the parent to choose. (a) Accept the second run per package, serial in the cut cards' chain, as a departure from D9's one run per package. (b) Drop the re-run from the four cut cards and from the overview's deletion decision, so the `## Deleted tests` accounting alone is the proof."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-fabriccore-host-git-rules.md#Intent
    summary: "Card 11 says commitRecordsPathsHeld and commitBoardPaths still return first on a skipped git or an empty path list. commitRecordsPathsHeld makes neither check; its caller commitRecordsPaths does (commitweftpaths.go:26-31). commitBoardPaths runs the local StageAndCommit before its empty-paths check, which guards only the host route (tentrecords.go:150-160). Built as written, the card adds an empty-path return ahead of the local commit."
    fix: "In card 11's routing bullet, replace the last sentence with this: `commitRecordsPaths` keeps its skipped-git and empty-path returns ahead of `commitRecordsPathsHeld`, and `commitBoardPaths` keeps its order, the local `StageAndCommit` when no host route applies and the empty-paths return only on the host route."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-landingshed-rig-flow.md#Intent
    summary: "Card 8 grounds TaskHead's wiring on finalize.go:1182 and finalize.go:1426. A local landing reaches neither: 1182 needs a judged fixer record, and 1426 needs a merge that is not up to date. The call the flow does reach with no nil guard is readMergeBefore's at parentmerge.go:34, which mergeParent calls at finalize.go:1394."
    fix: "In card 8's TaskHead bullet, cite `readMergeBefore` (internal/landingshed/parentmerge.go:34), called from `mergeParent` (finalize.go:1394), as the unguarded call the flow reaches, in place of finalize.go:1182 and finalize.go:1426."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/21-pairteardown-cut.md#Intent
    summary: "The comment at internal/pairteardown/followup.go:21 says TestReadRun pins runShedRow against the recipe package's value. Card 21 deletes TestReadRun, and its Intent names only teardown.go's comment."
    fix: "In card 21 step 6, add that the comment at `internal/pairteardown/followup.go:21` names the test that keeps the runShedRow pin, `TestReadRun_RowNamesMatchTheBattenRecipe` when step 2 keeps it, or the `TestTeardownRules` row that replaces it."
---

### [BLOCKING] Card 2 re-signs the ending helpers without listing their callers

**Location:** `_lym/plan/02-landingcore-finalize-steps.md`, the Edit list, the `Stop` bullet and the ImpactSummary.
**Issue:** `halt`, `stuck`, `fail`, `landingHalt`, `lockEnding` and `gateEnding` in `internal/landingshed/stuck.go` have 171 production call sites in 15 files. Making them take a `Stop` changes every one of those calls. Card 2 lists the helpers as plain Edit targets with no re-sign arrow, and its ImpactSummary claims unchanged signatures. `beamdescribe.go` (16 `fail` calls), `autorun.go`, `straylymdirs.go` and `landingrecord.go` are in no card. The rest sit in cards 3 to 7, which come after card 2, so card 2 cannot compile alone. A mapping helper beside the unchanged helpers carries the core's answer with no caller change.

### [MEDIUM] The flow tests have no file of their own

**Location:** cards 8, 14, 16 and 18, their Create lists.
**Issue:** Each card creates only an untagged support file `broadrig_test.go`, yet adds a tier1 test. A support file holds no test function under `PATTERN-test-speed`. Card 18's flows are in `gitrepo_test`, while its rig is in package `gitrepo`.

### [MEDIUM] gitrepo's retry step cannot reach the sleep seam from the external package

**Location:** `_lym/plan/18-gitrepo-rig-flows.md`, the `TestPushAndFetchFlow` bullet, and card 23 step 1.
**Issue:** `internal/gitrepo/pushretry_integration_test.go` is package `gitrepo`. It replaces `repo.pushSleep` and reads `pushMaxAttempts`, both unexported. A `gitrepo_test` flow can do neither, so a retry step there would either sleep the production backoff or drop the attempt-count check.

### [MEDIUM] One benign answer per fabric seam breaks kept TestChangeAnchor rows

**Location:** `_lym/plan/22-fabriccli-cut.md`, step 2.
**Issue:** The rows the card keeps over the relay and dobbies depend on fabric and lock failures that only the fake's fabric seams give: a failed apply, a standing record and a lock that fails (`internal/fabriccli/anchor_test.go:804-825`). A rule that those seams answer benignly in every row removes what those rows check.

### [MEDIUM] The always-alive lock store is deleted under tests that stay

**Location:** `_lym/plan/20-landingshed-cut.md`, steps 2, 3 and 6.
**Issue:** `newTestDeps` (`internal/landingshed/publish_test.go:92`) carries the always-alive store. The kept wiring tests in `finalize_test.go`, `finalize_gate_test.go`, `finalize_handoff_test.go`, `finalize_pr_test.go` and `verifygate_integration_test.go` call `newTestDeps`. Step 3 deletes the store, while step 6 marks it kept.

### [MEDIUM] RemoveRequest misses three of remover.run's choices that TestRemover holds

**Location:** `_lym/plan/13-fabriccore-anchor-remove-rules.md`, the `RemoveRequest` bullet.
**Issue:** `remover.run` (`internal/fabriccli/remove.go:63-124`) skips the reconcile for a gone worktree. It also refuses on a reconcile error and on a failed local read. TestRemover's rows at `remove_test.go:256-289` pin these choices. Card 22 deletes TestRemover, and no row of card 13 holds them.

### [MEDIUM] The landing-queue mark test's six shapes fold into one step

**Location:** `_lym/plan/14-fabriccli-rig-flows.md`, the anchor flow bullet.
**Issue:** `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes` (`internal/fabriccli/anchorqueue_integration_test.go:31-60`) runs six parent shapes. Card 14 adds one mark step, and card 22 deletes the test on the strength of that step.

### [MEDIUM] PATTERN backgrounds keep naming tests the cut deletes

**Location:** `_lym/plan/21-pairteardown-cut.md` and `_lym/plan/23-gitrepo-cut.md`, their Edit lists.
**Issue:** `pattern/PATTERN-run-fsm.md:21` and `:70` name `TestReadRun` and `TestPushRun_HandsOverOnATakeover` as holders of that pattern's rules. `pattern/PATTERN-tent-git-writes.md:172` names `TestMergeTree_InsideATentLeavesTheStoreUnchanged`. Each name would point at a deleted test.

### [MEDIUM] The gitrepo cards edit regions that 7fb00112a also changes

**Location:** `_lym/plan/23-gitrepo-cut.md`, steps 1 and 3, and card 17's Intent.
**Issue:** `7fb00112a` is not an ancestor of HEAD. It changes `push_test.go`'s imports, `TestPush`, `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` and `TestOwnBranchPlumbing`, and it inserts the in-process write just after `moveTrackingRef`'s keepNewer block. Card 23 rewrites builders in those files and folds the changed tests at a merge that comes only after it. Card 17 rewrites the switch beside the inserted lines. Each overlap is a likely conflict at Finalize's merge-in.

### [MEDIUM] Per-file deletion accounting is left to run time

**Location:** cards 20 to 23.
**Issue:** The rubric's deletion bullet wants each deleting card to list every test of a deleted file with its destination. The decision record sends deletion through the report of card 19, which the plan cannot read ahead of time. The parent decides which rule governs.

### [LOW] The cut cards run the redundancy report a second time

**Location:** cards 20 to 23 and the overview's deletion decision.
**Issue:** D9 sets one run per package, all of them in one card. Each cut card runs its package's report again.

### [LOW] Card 11 misstates where the routing functions' early returns sit

**Location:** `_lym/plan/11-fabriccore-host-git-rules.md`, the routing bullet.
**Issue:** The skipped-git and empty-path returns sit in `commitRecordsPaths` (`internal/fabricengine/commitweftpaths.go:26-31`). `commitBoardPaths` commits locally before its empty-paths check (`internal/fabricengine/tentrecords.go:150-160`).

### [LOW] Card 8 cites TaskHead calls that the local landing never reaches

**Location:** `_lym/plan/08-landingshed-rig-flow.md`, the TaskHead bullet.
**Issue:** `finalize.go:1182` and `:1426` are behind a judged fixer record and a merge that is not up to date. Lens guard-reach named `finalize.go:453` in their place, but that site lies behind `Queue == nil` (`finalize.go:446-448`), which the flow sets. The call the flow does reach is `readMergeBefore`'s (`internal/landingshed/parentmerge.go:34`).

### [LOW] followup.go's comment names the deleted TestReadRun

**Location:** `_lym/plan/21-pairteardown-cut.md`, step 6.
**Issue:** `internal/pairteardown/followup.go:21` names `TestReadRun` as the pin of `runShedRow`.

## Rejected

- Affected-set, card 14 lacks a `**Delete:**` target for `hubtemplates_integration_test.go`: the plan gate's `redundant-file-target` refuses that file beside the `beamHub` and `beamPairSlug` glyphs, which resolve into it (checked with `validate-plan --overlay`). Moving both members out of the file is how the card empties it.
- Repo-invariants F4, the preamble of `docs/research/test-git-call-sources.md`: the decision record does not have this task act on that study, so adding its preamble would be scope the answer key does not license.
- Card 8's `TaskHead` closure against D6 and `PATTERN-test-stand-ins` is not a defect. `gitrepo.Repo.RefSHA` is the exported production reader `loomcli` calls (`internal/loomcli/landingdeps.go:216-218`). D6's rationale admits a seam filled by an exported production reader. `loomcli` fills `TaskHead` inline, not through an unexported helper.
- Card 16's claim settlement against D6's "claim refusals": no claim refusal exists. `settleBoardClaim` warns and returns (`internal/pairteardown/claim.go:70-120`), so card 16's "a claim refuses nothing" is correct.
- Card 9's search: a scan of every fabriccore test of 25 lines or fewer found no other lone test beside a table of the same function. `TestTakeoverLockRefusal` and `TestScanFailurePollution` are the only tests of their functions.
- The claims that `finalize.go` is untouched in cards 3, 6 and 7 hold: every edited member lives in another file. The per-card tier0 estimates sum to about 3.7 seconds, under the overview's 4 and the 60-second budget.

## Focus departures

- "Card 12 also sets the engine builder cap: what count does the code hold?" — not established. `RequireFixtureBuilderCap` prints a count only when the cap is breached, and no lym verb reports the count, so the round could not read the figure. Card 12's no-higher-than-65 bound matches D7.
