## Batch 01-measure-before, attempt 1

Before figures for the six packages are in docs/benchmarks/test-cut-landing-fabric.md; all six passed on their first tier1 call.
Its other sections (Redundancy runs, Deleted tests, After, Baseline rises) are empty headings for later cards.
Read a package's cost with jq over `lym gate report`: `.package_costs[] | select(.package|endswith("/internal/<pkg>")) | {tier,latest}`; the raw report is too long to read.
A `lym gate test` result is too long to print; `tail` of its output keeps the summary.

Reads:
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file: Before table and the empty sections later cards fill

## Batch 02-landingcore-finalize-steps, attempt 1

internal/landingcore exists, with its leaf test, testmain and baseline raise (recorded in the figures file).
Shapes: Stop{Kind, Reason, HaltKind, Next}; a rule whose choice turns on reads returns the next read in Stop.Next,
as a PassStep (one enum for every step, in finalizesteps.go); the caller loops, setting facts.Last to the step it made.
landingshed maps a Stop to an ending with stopEnding (stuck.go).
syncParent moved to finalize_dirtyparent.go; finalize.go is 1469 lines, and cmd/lym's fileLengthRatchet says so.
The card gate does not run cmd/lym's file-length ratchet test: run it by `-- -run` after changing a listed file.
The card gate's comment lint wants every comment line to end a sentence or a clause and fit 120 characters.
decideHandOff is still called in pushParent alone, which this card did not edit.

Reads:
- `internal/landingcore/finalizesteps.go`: PassStep, PassFacts, NextPassStep and Finalize's other step rules
- `internal/landingcore/stop.go`: StopKind and Stop
- `internal/landingshed/stuck.go`: ending, its helpers, stopEnding and the reconcile reads
- `internal/landingshed/finalize.go` lines 321-760: Call, detachedStop, mergeUnlocked and landUnderLock asking the core
- `internal/landingshed/seam_enforcement_test.go`: landingshed's import allowlist, which already holds landingcore

## Batch 03-landingcore-queue-choices, attempt 1

The queue choices are in internal/landingcore/queue.go; landingshed asks them and keeps every read and effect.
Besides the planned names, queue.go exports HeldLandingBase (a held landing's diff base), tested in TestHeldLandingCommit.
The batch wait's poll constants moved into the core.
internal/landingshed/finalize_batch.go is at 998 lines of the 1000 cap: add nothing to it without moving something out.
The card gate output can end with a fixer reply that contradicts the tier lines; the tier lines and the exit code held.

Reads:
- `internal/landingcore/queue.go`: the queue's facts types, steps and choice functions
- `internal/landingshed/finalize_batch.go` lines 415-600: leadBatch, bisectBatch and failAsCulprit asking the core

## Batch 04-landingcore-gate-fixer-choices, attempt 1

The gate and fixer choices are in internal/landingcore/gate.go and fixer.go; landingshed keeps every read, effect and log line.
Gate reads a verdict needs come back as GateVerdict.Need, which verifyGate.judge in verifygate.go satisfies.
GateResultFacts has no memory-pressure field: no moved choice reads it, and Unjudged covers it.
verifyGate.headFailureReason is gone; checkHead builds the facts and calls verifyGate.judge.
judgeFixerChange, haltReviewCapped and endSpent moved to the new internal/landingshed/finalize_fixer.go; finalize.go is 1370 lines.
The halt texts of the fix review and the spent fixer stay in finalize_fixer.go, since NextFixStep answers only a step.
The card gate passed on the first try and needed no new baseline raise; the file-length ratchet test passed by `-- -run`.

Reads:
- `internal/landingcore/gate.go`: GateResultFacts, RerunChoice, JudgeGate and NarrowingTrusted
- `internal/landingcore/fixer.go`: NextFixStep, FixerTurn, JudgeFixReview and FixReviewAcceptance
- `internal/landingshed/verifygate.go` lines 323-520: checkResult, resultFacts, judge, the flaky rerun and the failed-test probe
- `internal/landingshed/finalize_fixer.go`: judging the fixer's change and the capped and spent halts

## Batch 05-landingcore-owner-preverify, attempt 1

The owner, lock recheck, pre-verify and hand-off choices are in internal/landingcore/owner.go; landingshed keeps every read and effect.
Beyond the planned names, owner.go exports OwnerStep, and stuck.go gained reportStop, the reconcile report's verdict as a landingcore.Stop.
pushParent moved to internal/landingshed/finalize_handoff.go; handedOverHalt and ownerHaltReason are gone from landingshed.
finalize.go is 1313 lines, and cmd/lym's fileLengthRatchet says so.
The card gate's cold fixer reworded three comments in owner.go (lint comments): end wrapped comment lines on a sentence or clause.
The farm ran short of free space on one tier0 run, and the gate reran it locally by itself.

Reads:
- `internal/landingcore/owner.go`: OwnerCheck, LockRecheck, NextPreVerifyStep, HandOffSteps and their facts
- `internal/landingshed/finalize_owner.go`: ownerChecks, ownerFacts, handOver and handedOverStop asking the core
- `internal/landingshed/finalize_preverify.go`: the pre-verify's reads asking the core
- `internal/landingshed/finalize_handoff.go`: decideHandOff and pushParent

## Batch 06-landingcore-prreview-choices, attempt 1

PR review's and the pull-request landing's choices are in internal/landingcore/prreview.go; the merge-retry and parent-push choices are in prmerge.go, split off for the 1000-line cap.
Their tables are all in prreview_test.go. Beyond the planned names, core exports GateRefusalReason and the enums and constants the facts need.
prreview.go of landingshed is at 952 lines of the 1000 cap, and finalize.go was not touched.
The card gate does not run the file-length test: check `wc -l` on new files, or run `lym gate test ./cmd/lym -- -run TestFileLength`.
The farm refused every gate call (septim runs another lym build); `--host local` works.

Reads:
- `internal/landingcore/prreview.go`: PRStatus, JudgePR, PRWake, NextPROpenStep, NextPRSessionStep and PRLanding with their facts
- `internal/landingcore/prmerge.go`: MergeRetry: squash, refused-merge retry, refusal reason and parent-push stop
- `internal/landingshed/finalize_pr.go` lines 185-520: parentPushBlocks, needsGitHubOnDisk, settledLanding and the landing decision asking the core

## Batch 07-landingcore-guard-premerge-align, attempt 1

The guard, pre-merge and ahead-align choices are in internal/landingcore/guard.go and aheadalign.go; landingshed keeps every read and effect.
NextPreMergeStep answers only a step; the stuck texts come from the added PreMergeRefusal, and the ahead-align failure text from AheadAlignFailure.
finalize.go was not touched and no baseline was raised.
The farm refused the gate call (septim runs another lym build); `--host local` works, and a gate slot wait can take several minutes.

Reads:
- `internal/landingcore/guard.go`: LockWait, NextPreMergeStep, PreMergeRefusal and their facts
- `internal/landingcore/aheadalign.go`: NextAheadAlignStep, AheadAlignFailure and AheadAlignFacts
- `internal/landingshed/parentguard.go` lines 55-200: ensure, lockWaitKind and pauseRequested asking the core
- `internal/landingshed/premerge.go`: preMerge.clear looping over the core's steps
- `internal/landingshed/aheadalign.go` lines 252-413: RunAheadAlign and aheadAlignSession.check asking the core

## Batch 08-landingshed-rig-flow, attempt 1

landingshed's rig is internal/landingshed/broadrig_test.go (package landingshed_test): newLandingDeps, landingRigParentSlug, requireParentHolds and the plainTrackedHub template; its flow is in localflow_integration_test.go.
newLandingDeps also sets RecordsDir and MergeRecordPath to their production paths, and its Shuttle is tmuxrec.IdleSession(t, "session-start-stop").Runner.
The landingshed test-count baseline is raised and named in the figures file.
fabriccore's three lone error-path tests are now rows; no baseline raise was needed for it.
The batch gate passed; it takes about 15 minutes over several calls.

Reads:
- `internal/landingshed/broadrig_test.go`: landingshed's rig: the hub template, the production Deps of a local landing and the parent assertion
- `internal/landingshed/localflow_integration_test.go`: the tier1 flow of a lone local landing
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file, with the Baseline rises lines

## Batch 10-fabriccore-destroy-ownership, attempt 1

The destroy gate's ownership rules are in internal/fabriccore/ownership.go (PathProof and BranchProof name the kinds);
fabricengine/destroygate.go reads the facts and asks. destroy.go was not touched.
internal/fabriccore's test-count baseline is raised and named in the figures file, so cards 11 to 13 need no further raise for it.
The card gate runs tier0 only; the engine's gate flow was checked by `lym gate test --tier 1 ./internal/fabricengine -- -run TestDestructionGate`.
The card gate's comment lint rejects a comment line that wraps mid-clause.

Reads:
- `internal/fabriccore/ownership.go`: PathOwnershipFacts, BranchOwnershipFacts and their two rules
- `internal/fabricengine/destroygate.go`: the engine's readers of those facts

## Batch 11-fabriccore-host-git-rules, attempt 1

The host git, records, Bolt and tent-routing rules are in internal/fabriccore/hostgit.go; fabricengine reads the facts and acts.
HostGitFloorSource answers the next ref to read, and HostRecordsPull also answers read steps beyond refuse, nothing and fast-forward.
HostRoutes with an empty OwnDir answers whether the write may still go to the host, before the own pair is resolved.
The fabriccore test-count raise of card 10 held; no new raise was needed.
The card gate runs tier0 only; the host git flows were checked by `lym gate test --tier 1 ./internal/fabricengine -- -run 'HostGit|Tent|HostRecords|HostBolt'`.
The gate waits for farm slots over several calls; one farm run ran out of space and was rerun locally by the gate.

Reads:
- `internal/fabriccore/hostgit.go`: the host git operation and routing rules with their facts
- `internal/fabriccore/hostrun_test.go`: TestHostRunRules' refusal rows and the TestHostGitChoices table
- `internal/fabricengine/tentrecords.go` lines 50-165: the engine's readers of the routing facts

## Batch 12-fabriccore-engine-misc-rules, attempt 1

The rescue rules are in internal/fabriccore/rescue.go; the changed-config, leftover, pair-complete and code-worktree rules are in leftovers.go;
the archive tag and namespace rules are in ownerarchive.go. internal/fabricengine reads the facts and acts.
fabricengine's builder cap is 64. The fabriccore test-count baseline was raised again and named in the figures file.
The card gate takes about 15 to 20 minutes over several calls, mostly waiting on farm slots.
Its cold fixer rewords comment lines that do not end on a sentence or clause; the edits land in the uncommitted tree, so reread before editing again.

Reads:
- `internal/fabriccore/leftovers.go`: EmptiedDirs, LeftoverIgnoreFile, ChangedConfigFiles, PairIncompleteReason and CodeWorktreeSkip
- `internal/fabriccore/rescue.go`: RescueChoice and RescuedBranch with their facts
- `internal/fabriccore/ownerarchive.go`: ArchiveTagChoice, ArchiveTagNamespace and the owner archive rules

## Batch 13-fabriccore-anchor-remove-rules, attempt 1

The anchor change rules are in internal/fabriccore/anchorguard.go and the remove rules in removeverdict.go; fabriccli keeps every read and effect.
fabriccli's stoppedRemoveRefusal, stopsRemoval, sideRecords and sideBolt are gone: their rules are in fabriccore.
fabriccli's TestRemoveVerdict is deleted; TestRemover and TestChangeAnchor stay as they were for card 22.
The fabriccore test-count baseline was raised again and named in the figures file.
gofmt -l lists internal/fabriccore/rescue_test.go, which this card did not touch; the card gate passed with it.
The card gate's cold fixer committed its own comment split as 05fb5fcb2.

Reads:
- `internal/fabriccore/anchorguard.go`: AnchorOwnerRefusal, AnchorFailChoice and their facts
- `internal/fabriccore/removeverdict.go`: RemoveRequest, RemoveVerdict, RemoveOriginUnreachable and their facts
- `internal/fabriccli/anchor.go` lines 205-320: refuseAnchorChange, refuseForeignOwner and refuseUnfinishedRun asking the core
- `internal/fabriccli/remove.go` lines 55-160: remover.run, settleGonePair and removeVerdict asking the core

## Batch 14-fabriccli-rig-flows, attempt 1

fabriccli's rig is internal/fabriccli/broadrig_test.go (beamHub, copyCLIHub, runFabricVerb); hubtemplates_integration_test.go is deleted.
The other builders still sit in their test files for card 22.
The fabriccli test-count baseline is raised and named in the figures file.
Card 22: TestCommand_PairLifeFlow is broad, not a copy of the five older scenarios. It does not hold, among others, the clone's seam warning,
the warp_binding and rejected-board-push reconciles, adopt-local, --parent, the teardown-lock push skip, or the cleanup and remove refusal steps.
Keep a test whose rule no row or flow holds.
The anchor flow reaches three shapes of the queue-mark table (unwritable ledger, one landing per owed commit, commits the repository lacks);
the other rows of TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes are not in a flow.
Test setup facts: the origin reconcile judges an entry only when the prime holds a run status record of the slug,
a record reading done counts as the run's own landing and is not judged ended,
and a pair's own owed landings sit under pushledger.RecordsKey(records sibling), not LandingKey.
A flow that enters through a verb before any hub template is built must call hubforge.InstallRequiredSeams.

Reads:
- `internal/fabriccli/broadrig_test.go`: the fabriccli hub templates and the verb runner
- `internal/fabriccli/pairlife_integration_test.go`: the pair-life flow with the stopped, ended and unreachable-origin removals
- `internal/fabriccli/anchor_integration_test.go` lines 140-330: TestCommand_Anchor's refused-move and queue-mark subtest

## Batch 15-pairteardown-rules, attempt 1

Teardown's choices are in internal/pairteardown/rules.go, rows in TestTeardownRules (rules_test.go).
Where a rule's signature answers only a flag or step, the caller asks it again after each read.
endOwnedBeforeSession moved to busy.go to keep teardown.go (969 lines) under the 1000 cap; the card gate
skips the file-length test, so check `wc -l`.
The pairteardown test-count baseline is raised and named in the figures file.
The card gate takes several calls, mostly waiting on farm slots; its cold fixer edits files and can commit.

Reads:
- `internal/pairteardown/rules.go`: each teardown rule with its facts and step types
- `internal/pairteardown/rules_test.go`: TestTeardownRules, one row per rule
- `internal/pairteardown/teardown.go`: Teardown, New, EndSession, RemovePair, waitQuiet and probeQuiet asking the rules
- `internal/pairteardown/busy.go`: endOwnedBeforeSession and the busy refusals
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file, with the Baseline rises lines

## Batch 16-pairteardown-rig-flow, attempt 1

pairteardown's rig is internal/pairteardown/broadrig_test.go (plainPairShape, primedPair, copyTeardownHub, requirePairState,
registerLiveProcess, holdRunLockFromLiveProcess); its flow is endedpair_integration_test.go, TestTeardown_EndedPairFlow.
holdBoardEntry, writeStatus, requirePairGone, ownerArchiveTags, skipBackoff and handOverFixture.plantRunRecord still sit
in older test files the flow calls, so card 21 must move each one before deleting its file.
The flow writes a park marker before a busy refusal, so the quiet probe reads the locks alone and starts no tmux.
It holds these checks: the orphan refusal for a batten run directory only (not the board-entry, live-process or
refused-push ones), the bench removal without the refused archive push, and none of the takeover push variants
beyond a pair's own rejected push.
The pairteardown test-count baseline is raised again and named in the figures file.

Reads:
- `internal/pairteardown/broadrig_test.go`: the pairteardown hub rig
- `internal/pairteardown/endedpair_integration_test.go`: the tier1 flow of the package, for deciding which narrow tests it covers

## Batch 17-gitrepo-rules, attempt 1

gitrepo's push choices are in internal/gitrepo/pushrules.go; TestPushRules and TestPushErrorMapping are in pushrules_test.go.
chooseTrackingRefMove also answers trackingRefReadAncestry, and moveTrackingRef reads IsAncestor and asks again.
The gitrepo test-count baseline is raised and named in the figures file.
Existing behaviour, left unchanged: on a "fetch first" refusal lastLineHolding picks git's "hint: Updates were rejected ..." line,
not the "! [rejected]" line, so ErrPushRejected's detail carries the hint. The new rows assert only the sentinel there.
To record stderr from a tier1 test, pass --host local: a farm run writes no file on this machine.
The card gate's cold fixer rewrapped three comments in pushrules_test.go before the commit.

Reads:
- `internal/gitrepo/pushrules.go`: the push destination, record and tracking ref choices with their facts
- `internal/gitrepo/pushdestination.go`: resolvePushDestination, recordPush and moveTrackingRef reading facts and asking the rules
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file, with the Baseline rises lines

## Batch 18-gitrepo-rig-flows, attempt 1

The farm refused every gate call (septim runs another lym build); every card and batch gate passed with --host local, so tier2 to tier5 did not run.
gitrepo's rig is internal/gitrepo/broadrig_test.go and its five flows are in flows_integration_test.go.
The flows use helpers that still sit in older test files: awaitQueuedPushes, pushUnderHeldLock, remoteRefsHeldWindow,
requireNoRebaseInProgress, checkOutInto, storePack and the child-body env constants of push_test.go. Card 23 must move each before deleting its file.
The flows skip the reads parity_test.go holds, push retry, the trace line and the host-wait and pause gate under the remote-refs lock.
The redundancy tool finds no coverage for a test that runs git, so the candidate lists are short; the saved files are under .scratch/.
Card 20 deleted only TestVerifyGate_Cancellation: the other candidates and core-row tests each assert something no row or flow holds,
and the figures file's landingshed part says why each is kept. builderCallCap is 44, the exact count.
Card 20's commit carries a Loosened-Check line for that fold, although no assertion was loosened.

Reads:
- `internal/gitrepo/broadrig_test.go`: the gitrepo rig: NewRigRepo, NewRigRemote, RigClone, RigCommit, RigRefSHA
- `internal/gitrepo/flows_integration_test.go`: the five family flows, for deciding which per-operation tests they hold
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file, with the redundancy candidates, Deleted tests and Baseline rises

## Batch 21-pairteardown-cut, attempt 1

Both cut cards deleted little: most narrow tests assert something no rule row or flow step holds, so they stay, each named with its reason in the figures file's Deleted tests part.
runFakes, removeRecorder, recordingRemover and fakeSubstrates were not removed for that reason; the inventory rows say which tests keep them.
pattern/PATTERN-run-fsm.md is unchanged, since TestReadRun and TestPushRun_HandsOverOnATakeover both remain.
Builder caps: pairteardown 128, fabriccli 292.
The one new flow assertion is TestCommand_Anchor's unknown-slug refusal, and TestTeardownRules gained two draft-claim rows.
The card gates take 10 to 15 minutes over several calls; their cold fixer rewraps comment lines in the uncommitted tree.

Reads:
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file: Before table, Deleted tests parts with the kept tests, empty After section and Baseline rises
- `internal/pairteardown/broadrig_test.go`: pairteardown's hub rig
- `internal/fabriccli/broadrig_test.go`: fabriccli's hub and repository builders and verb runner

## Batch 23-gitrepo-cut, attempt 1

The farm refused gate calls (no farm connected to septim's listener); every gate passed with --host local, so tier2 to tier5 did not run.
Card 23 deleted only tests a flow step or push rule row holds, adding a few assertions to the flows; other narrow gitrepo tests stay.
The rig builders are all in broadrig_test.go; push_test.go binds newBareRemote, newRepoWithRemote and cloneFromBare to them.
builderCallCap for gitrepo is 390, the exact count. No cost baseline was raised.
After figures: fabricengine's tier1 run count went 97 to 130 and git calls 5084 to 5490 with unchanged test lines; the cause was not established,
and the after calls ran on host neve while the before calls ran on septim.

Reads:
- `internal/gitrepo/broadrig_test.go`: the gitrepo rig: every repository, remote, clone and linked-worktree builder
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file: before and after tables, deleted and kept tests, baseline rises
