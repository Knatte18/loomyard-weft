```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness — each function/branch, the case run, correct or not**

- `makeCLICloneWarpBare` (cli_test.go:58-71) — case: `backend/CLAUDE.local.md` made as a dir holding `keep`; `git add README.md backend` takes it. Correct.
- `TestCommand_CloneFlow` / `OneURLCloneOfAnUnboundWeftIsTheEngineRefusal` (cli_test.go:134-148) — case: unbound weft; `CloneHub` → `ErrNoWarpBinding`, CLI exit 1 with identical text; failure returns before the clone. Correct.
- `CloneDoesEverything` (cli_test.go:161-318) — case: failing seam on `backend` anchor; made event fires before the stamp exists; `seam_warning` non-empty; `mailed` empty; markers in `tracked`. A missing `seam_warning` → Fatalf before the made-event read. Correct.
- `ACloneWhoseHubWalkFailsCarriesTheSeamWarningInItsError` (cli_test.go:324-349) — case: `CloneAndWire` returns nil (regression) → `t.Fatal` before `hubforge.RegisterTeardown`, so the second hub is never torn down; likewise when no made event fired. The deleted version registered teardown before checking the error (worktreeseam deleted lines 85-90). Not correct on the failure path.
- Reconcile steps (cli_test.go:359-463) — case: `hooksDir` from `weftBare` instead of `remote get-url`; the board's origin is the weft URL the clone was given, so same directory. The pre-push `git push origin HEAD` at 413 would fail if the second clone had moved origin main; the gate passed, so it did not. Correct.
- `AFailingSeamNeverFailsAPull` (cli_test.go:465-512) — case: pulled hub copied before the seam install; prime rendered path made a dir; pull exits 0, warning in output, log and prime side. Correct. Note: a failed `CloneDoesEverything` returns at 317 and skips this independent step (coverage loss on failure only, no false pass).
- `BypassPushAdvancesBothUpstreamsAndPointsTheTraceSinkAtItsHub` (pushsyncstatus:69-93) — case: only a records commit is unpushed; `wantWarpSHA` is prime HEAD, already equal to `CodeBare` HEAD before the push. The warp assertion holds even if the bypass pushed no warp side, so "AdvancesBothUpstreams" is unchecked for warp. Weft side checked. Partly vacuous.
- `PrimePushReportsItsUnpushedCodeBranchAndPushesRecords` (pushsyncstatus:97-119) — case: unpushed warp + weft commit; `code_push_skipped` names the branch, weft bare advances, warp bare unchanged. Correct.
- `PushSkippedWhileTeardownLockHeld` (pushsyncstatus:124-226) — case: `lockedPair` added after the prime's unpushed warp commit; lock released by the subtest `t.Cleanup` at its end. Correct.
- `PushAndUnwireATaskPair` (pushsyncstatus:160-210) — case: own hub copy shadows `h`. Correct.
- `WithPushesSkipped` / `PushPushesNothing` (pushsyncstatus:214-241) — case: `WeftBase/_lym/placeholder` written "modified" (differs from the bypass step's committed "bypass push test"), so push commits and pushes nothing; the weft check is real. The warp check is vacuous (the prime never pushes code), as in the deleted test. Correct as before.
- `SyncStillCommitsLym_…` / `SyncInATaskPairSpawnsBothSides` (pushsyncstatus:248-285) — case: `SyncInATaskPairSpawnsBothSides` uses `lockedPair` from `PushSkippedWhileTeardownLockHeld`, whose `t.Run` result is not gated (line 124); if that add fails, the sync step runs on a missing pair and fails with unrelated noise (no false pass). Otherwise correct.
- `AddSpawnsThePairPushAndReportsAFailedSpawnWithoutFailing` (pushsyncstatus:289-333) — case: spawn-fails row; seam restored before Fatalf; `push_error` equals `spawnErr`. Correct.
- `copyLandedPairHub` (removelanding:372-384) — case: held commit in the records sibling unpushed, landing commit with trailer on the prime unpushed; matches the deleted template's Build. Correct.
- `requireRemoveRefused` (removelanding:394-422) — case: single plain remove refused; origin refs unchanged; entry not done. Correct.
- `TestCommand_RemoveScenario` steps on one hub (removelanding:433-534) — case: step 2 leaves the board entry "running · Finalize" and the ledger deleted; step 3 rewrites the landing key with `Dropped`, so `LandingStands` → false at landingstands.go:44, and remove `--remote` checks hold. The board entry step 3 no longer seeds itself is the same one step 2 left. Step 2 gated with `if !t.Run`. Correct.
- `ALandingWithPushesOffIsTornDownWithPushesBackOn` (removelanding:556-571) — case: `FABRIC_SKIP_PUSH=""` → `unrecordedLandingStands` runs; board entry done → the landing is settled; pair removed. Correct.
- `pushOriginOnlyWeftBranch` / adopt-remote steps (adoptremote:41-56, 144-177) — case: new signature at every call site; `requireOnBranches(adoptBranch)` follows the checkout step that now leaves the pair on `adoptBranch`. Correct.
- anchor step "The verb prints the anchor and moves a pair to sub" (anchor:275-454) — case: parallel, own hub; body unchanged. Correct.
- `CleanupRemoteKeepsAnOpenPRBranchAndApplyDeletesTheLandedCandidate` (cleanupremove:469-539) — case: merged-PR stub returns 0; has-pr kept, gone-landed deleted. Correct.
- `CleanupRemoteSweepsAWeftBranchOnlyOriginHolds` (cleanupremove:540-657) — case: origin board holds `adopted` running, local board holds `adopted`; `left` has no entry on either board → `runNeed` stands=false, here=false → swept and archived; `adopted` RunHere → skipped. A nil `branchEntry` is caught by its own Errorf. Correct.
- `AddOverALeftoverWarpIsABarePreflightError` (addreconcile:11-27) — case: an origin branch whose tip is a child of the prime HEAD, with no records branch, is judged a refused leftover with no mutation. Correct. The pushed origin branch persists for the later steps of the shared hub; the gate passed.
- `hubtemplates_integration_test.go` — case: removal of `landedPairHub` leaves no caller. Correct.

**Findings**

1. LOW — design — `internal/fabriccli/cli_test.go:337-344` — On a regression (clone succeeds, or no made event), the second-clone step fails fatally before `hubforge.RegisterTeardown`, so that hub is never torn down. Evidence: cli_test.go:337-344 vs the deleted worktreeseam_integration_test.go lines 85-90, which registered before checking the error.
2. LOW — design — `internal/fabriccli/pushsyncstatus_integration_test.go:69-89` — The bypass step's name and comment claim both upstreams advance, but no warp commit is unpushed: `wantWarpSHA` already equals `CodeBare` HEAD, so the warp-side assertion cannot fail. Evidence: pushsyncstatus:70-75, 87-89.
3. NIT — design — `internal/fabriccli/pushsyncstatus_integration_test.go:124, 269-285` — `SyncInATaskPairSpawnsBothSides` depends on `lockedPair` from `PushSkippedWhileTeardownLockHeld`, whose `t.Run` result is not gated, so a failed add cascades into an unrelated sync failure. Evidence: pushsyncstatus:124-127, 270.

Tool calls: none.
Throwaway repositories: none created.
