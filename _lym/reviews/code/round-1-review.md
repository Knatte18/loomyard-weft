---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcore/disagreeingseed_test.go#TestDisagreeingSeedRefusal
    summary: "A test of one loom refusal, which PATTERN-refusal-way-forward forbids for internal/loom* packages; the live step of TestLoomVerbsOverABadReedPair already reaches the same refusal."
    fix: "Delete internal/loomcore/disagreeingseed_test.go. The step \"step refuses a seed of the wrong parent with the unseeded kind and a way forward\" of TestLoomVerbsOverABadReedPair (internal/loomcli/smoke_prebootstrap_integration_test.go) keeps the refusal reached, asserting its rm and re-seed way forward and the unseeded kind. Unverified: that the live step fails once the refusal stops wrapping shedrun.ErrDisagreeingSeed. The kind \"unseeded\" is assumed to come from that wrap, and the code mapping the error to the kind was not read."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/loomcli/finalize_queue_batch_test.go#TestFinalizeQueue_LandsABatch
    summary: "Deleting TestFinalizeQueue_LeavesOutAMember and ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt leaves no test that drives memberLandingDeps reading a member's leave-out facts from a real hub. The summary's claim that landingshed's member rows replace them is not borne out: those rows existed at the base and decide over hand-built facts."
    fix: "Add a phase to TestFinalizeQueue_LandsABatch, after a q.clearQueue(), that rebuilds the deleted leave-out batch on fresh slugs through q.addWorked, q.addRun and q.join. Plant each cause that memberLandingDeps reads from the hub: a live pause record, a dead owner PID, a task head moved after the batch was taken, a task branch behind origin, a parent owned elsewhere, an unreadable beam.pull_request, a missing pair directory, an ended entry, a beam owned on origin alone and a pawl beam with a child pair. Assert that each is left out with no outcome while one standing member lands. Reuse the setup of the deleted test, shown in the diff of finalize_queue_integration_test.go, and re-add its amendMember helper for the per-member seams. Fold the batch-size and join-order checks into the same phase with deps.Config.BatchMax. Then change the sentence \"its causes are landingshed's member rows\" in _lym/landing/summary.md to say the live leave-out batch is kept as one phase."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/loomcli/finalize_queue_batch_test.go#TestFinalizeQueue_BatchMeetsAMovingParent
    summary: "No test replaced ARunWithAFixerChangeLeadsNoBatch. It pinned that a leader holding a fixer change gets the failed outcome on its own entry before the unlocked fix review, so other batches leave it out, and that the waiter is untouched. The decideLead rows only cover that such a leader does not lead."
    fix: "Add a phase to TestFinalizeQueue_BatchMeetsAMovingParent, before AParentMovedDuringTheGateIsRebuiltOnAndGatedAgain, which opens with q.clearQueue(). In the phase: q.addWorked(\"fixlead\", \"fixwaiter\"); q.join(\"fixwaiter\", true); deps := q.leader(\"fixlead\", 5, \"true\"); q.recordFixerChange(\"fixlead\"); q.requireLandingStop(deps). Assert !q.parentHolds(\"fixlead.txt\") and !q.parentHolds(\"fixwaiter.txt\"), then q.requireOutcome(\"fixlead\", landingqueue.OutcomeFailed) and q.requireOutcome(\"fixwaiter\", \"\"), as the deleted test did."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/finalize_queue_bisect_test.go#TestFinalizeQueue_BisectsAFailedBatch
    summary: "Nothing pins bisectBatch's halt on an unjudged gate in the middle of a bisection (finalize_batch.go:520). The c6838c6ac Loosened-Check trailer says stepAfterBisection rows pin the memory-pressure routing, but stepAfterBisection takes no unjudged input."
    fix: "Add a last phase to TestFinalizeQueue_BisectsAFailedBatch that restores the deleted AMemoryPressureStopMidBisectionHaltsTheLeader row on fresh slugs. Call q.clearQueue() and q.addWorked for a leader and two members, and q.join the members. Build gate from q.headGate(\"\") plus a flag file that makes the first run exit 1 with gateslot.TierSummaryLine(gateslot.RunRecord{ExitCode: 1}, \"/runs/tier0.log\"), and every later run cat a file holding gateslot.MemoryPressureLine(\"tier1 (exit 1)\") and exit 1. Then q.requireLandingStop(q.leader(...)). Assert recordedLines has 2 lines and that each member's outcome is \"\". Keep the first-gate memory-pressure row deleted if wanted: judgeBatchGate's MemoryPressure row and the batchGateUnjudged case at finalize_batch.go:469 cover it."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush_PlainRunsOnThePrime
    summary: "ALandingCommitRemovedFromTheParentIsNotPushed was deleted with no trailer. No test now reaches pushParent's p.Carries(\"\", tip) read, which keeps a commit the parent dropped off origin. The decideParentPush row sets carried by hand."
    fix: "Append a last step to TestParentPush_PlainRunsOnThePrime. Its pool of run slugs, slugs, is used up, so the step adds its own run with f.addRun(\"removed\", \"\", false). Then: before := f.originTip(f.branch); tip, _ := f.land(\"removed\", target); gitkit.Git(t, prime, \"reset\", \"-q\", \"--keep\", \"HEAD~1\"); f.pass(target). Assert f.requireRefusal(\"git merge --no-ff \" + tip), f.originTip(f.branch) == before and !f.done(\"removed\"), as the deleted test did."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/driftwiring.go#replacedDecisionRecord
    summary: "The loop now runs RecordsCommitIsAfter, a git spawn, for every replace commit that names the record, where the base stopped at the newest. Reads slow down as the replace history grows, and a failed check on an older commit fails the whole read though it cannot change the result. This contradicts the summary's \"behaviour unchanged\"."
    fix: "In the loop of replacedDecisionRecord, internal/loomcli/driftwiring.go, add a break right after the block that fills replaces[i].AfterSince, guarded by `if replaces[i].NamesRecord`. Only the newest naming commit then pays the git check, and the read stops at it as the base did. Leave the later entries zero: loomcore.NewestReplacedRecordCommit skips any entry whose NamesRecord is false."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The board entry's targets of 15 s at tier1 and 30 s at tier2 are not met. After-figures are 30.9 s and 49.3 s at tier1, 53.2 s and 47.6 s at tier2, and tier1 still copies a hub per flow. No recorded parent ruling accepts the shortfall."
    fix: "Leave the code as it stands and defer to the run's parent. The parent either accepts the measured figures as the task's result, or files the remaining tier1 and tier2 speed work as a board note for a new task."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/loomcli/finalize_queue_bisect_test.go#TestFinalizeQueue_BisectsAFailedBatch
    summary: "None of the range's Loosened-Check trailers gives a measured cause. Their causes are \"needed a hub of its own\", \"the landings now share one hub\" and \"the test moved to tier1\", which the rubric counts as findings."
    fix: "Restore the loosened checks that F2 through F5 name. For each check that stays loosened, add an empty commit to the range whose Loosened-Check trailer names it with a measured cause. Take the time its own hub cost from an existing gate log or from docs/research/speed/test-time-remeasure-2026-12-06/report.md, for example TestFinalizeQueue_LeavesOutAMember at 43.2 s. Cover the e004b2495 resume check (reed state file read in place of a live session) and the 682296043 PushNow check this way, giving each its measured seconds."
  - id: F9
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/smoke_recordseedresume_test.go#runRecordSeedResume
    summary: "The ReseededArras case of TestRecordSeedStuck_ResumeRunsDiscussion was dropped from tier2 with no trailer. It pinned that a re-seeded arras run's start puts the driver to work on Discussion-Write and that the resume after it reports \"the run is already running\". The tier1 bad-reed flow stops at reed Up and cannot show either."
    fix: "Add a pair slug, for example flowRecordSeedArrasSlug = \"flow-record-seed-arras\", to the constants and to flowHubRegistration in internal/loomcli/smoke_test.go. Add a scenario row for it in TestSmokeProviderlessHubFlows that runs a copy of runRecordSeedResume with the deleted case's steps: seed arras, plantStuckAtRecordSeed, remove the seed and seedGoRun tapestry, goto Discussion-Write, then \"loom start\" and waitForCurrentProducer(Discussion-Write). Finally run \"loom resume\" and assert the message \"the run is already running\"."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/smoke_drivingsurface_test.go#runLLMSeededStart
    summary: "The llm-seeded \"shed step adds no status strand\" check was dropped. The file comment still says lym shed step adds no status strand whatever the seed. The go-seeded shed step is still driven, but only beside a pre-existing strand."
    fix: "In runLLMSeededStart, add t.Run(\"shed step adds no status strand\", func(t *testing.T) { requireNoStatusStrandAfter(t, exe, loc, worktree, env, \"shed step\", \"shed\", \"step\") }) after the loom step subtest and before the start subtest, as the deleted llm driver subtest ran it."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcore/doc.go:2
    summary: "loomcore's closed import set and no-I/O rule are stated only in doc.go. PATTERN-leaf-packages has no entry for it, unlike stopclass and runfsm, which carry the same rule."
    fix: "Add a section `## internal/loomcore` to pattern/PATTERN-leaf-packages.md: \"Imports only the standard library and does no I/O. It holds the lym loom verbs' decisions as functions from plain facts; the verb that reads the hub hands them in.\" Keep the doc.go sentences as the package's own description."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/resumerefusal_integration_test.go:3
    summary: "Two comments name tests the diff renamed: this one names TestLoomFailedReedUpRefuses, and smoke_test.go:16 names TestLoomPreBootstrapPair. Both are now TestLoomVerbsOverABadReedPair."
    fix: "In internal/loomcli/resumerefusal_integration_test.go:3, replace TestLoomFailedReedUpRefuses with TestLoomVerbsOverABadReedPair. In internal/loomcli/smoke_test.go:16, replace TestLoomPreBootstrapPair with TestLoomVerbsOverABadReedPair."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/runshub_helper_test.go:23
    summary: "The leftOutMemberSlugs doc comment still describes the deleted leave-out batch test, and runsHubStartStates still lists start states no test copies any more."
    fix: "Reword the leftOutMemberSlugs comment to say it is the pool of run names TestParentPush_PlainRunsOnThePrime takes its runs from, or rename it to match. Remove each runsHubStartStates entry that no newRunsFixture call copies. The remaining callers are the worked one, two, three and four slugs, the worked one, three and pool slugs, and the unworked one and two. Unverified: the full caller list beyond the affected-set lens's search."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcore/beammembers_test.go#TestReceiverWorktrees
    summary: "TestReceiverWorktrees and TestMemberPairNames' first row repeat what TestBeamHub_DecisionSeamsAndTheProjectRecordCommit asserts at tier1. That test pins the member with a pair and the forked pair chosen and the member with none left out, and checks the receivers for a project record and a discussion record."
    fix: "Delete TestReceiverWorktrees, and the row AMemberWithAPairAndAForkedPairAreBothChosenButNotAMemberWithNone of TestMemberPairNames, from internal/loomcore/beammembers_test.go. Keep the rows APairThatIsBothAMemberAndForkedIsChosenOnce and ABeamWithNothingUnderItChoosesNone, which the tier1 test does not reach."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/runpusher/parent_decide_test.go#TestDroppedRefusalNamesTheRebaseAndThePushStep
    summary: "TestDroppedRefusalNamesTheRebaseAndThePushStep and TestLedgerEntryAfterASettleOrADropOwesTheHandOverOfARunOwnedElsewhere are a per-refusal test and a per-helper test. The live parent-push flows already reach both refusals and both ledger helpers."
    fix: "Delete both tests from internal/runpusher/parent_decide_test.go. TestParentPush_PlainRunsOnThePrime reaches droppedRefusal through requireRefusal(\"rebase\", ...). TestParentPush_BeamRunsOnThePrime reaches settleLandingOwedElsewhere and dropLanding with an owner through requireHandedOver. ADroppedLandingAloneResetsTheParentAndKeepsItsRecordsHeld reaches the owned-here drop. Unverified: that requireHandedOver asserts the ledger's hand-over entry, since its body was not read."
  - id: F16
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcore/peerrecipe_test.go#TestProducerRow
    summary: "TestProducerRow repeats the row positions TestPeersVerb already pins through recipeRow. TestPeersVerb covers each recipe's later rows and a running peer whose producer names no row and reads 0."
    fix: "Delete TestProducerRow from internal/loomcore/peerrecipe_test.go. Unverified: whether TestPeersVerb reaches a board status that is no run status; if it does not, keep only the row AStatusThatIsNoRunStatusIsZero."
  - id: F17
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestAheadAwait_OverRealHub
    summary: "The live refusal row \"a commit of the task branch over a hand commit of the local parent\" re-checks a grouping that TestHeadAheadWording's row OwnCommitsOverAParentCommitNameBothKinds now pins at tier0. Every fact it reads, an own commit and a parent commit, is read by another live row."
    fix: "Delete the refusals entry named \"a commit of the task branch over a hand commit of the local parent\" from TestAheadAwait_OverRealHub in internal/loomcli/aheadawait_integration_test.go."
  - id: F18
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/runpusher/parent_decide_test.go#TestDecideParentPush
    summary: "Rows of TestDecideParentPush take their expected reason and way forward from owned.reason and owned.wayForward. ownerBlocker computes those, the same helper the code under test uses, so the expectation is built the way the code builds it."
    fix: "In the rows AnOlderTipIsPushedWhileANewerRunOwnedElsewhereIsHeldBackOnThePrime and ABeamParentIsHeldBackWholeByARunOwnedElsewhere, replace owned.reason with the literal `the landed run moved is owned by machine \"elsewhere\"`. Replace owned.wayForward with \"run `lym adopt moved` on this machine, then run \" + decideStep + \", or leave the run to its owner\"."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius names landing, but the diff also changes loom start's stored-record gate, the disagreeing-seed refusal, the peers rows, the decision receivers and the drift replaced-record read."
    fix: "In the Merge danger section of _lym/landing/summary.md, set the blast radius line to `**Blast radius:** loom`."
---

### [BLOCKING] A dedicated test of one loom refusal

**Location:** `internal/loomcore/disagreeingseed_test.go#TestDisagreeingSeedRefusal`

**Issue:** PATTERN-refusal-way-forward binds the `internal/loom*` packages and says refusals are tested broadly, never one test per refusal (`pattern/PATTERN-refusal-way-forward.md:3,9`).
The diff adds `TestDisagreeingSeedRefusal`, which pins this one refusal's full text and its sentinel wrap.
The step "step refuses a seed of the wrong parent with the unseeded kind and a way forward" of `TestLoomVerbsOverABadReedPair` already drives the verb into the same refusal and asserts its way forward.
The refusal's own-row exception covers a case that broke before, and the live step already serves as that row.
A second test for one refusal violates a listed constraint.

### [MEDIUM] The live leave-out batch and its fact reads lost all coverage

**Location:** `internal/loomcli/finalize_queue_batch_test.go#TestFinalizeQueue_LandsABatch`

**Issue:** The board entry asks that every behaviour the old tests pinned stays covered at the cheapest tier that can show it.
The deleted `TestFinalizeQueue_LeavesOutAMember` and `ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt` drove loomcli's `memberLandingDeps` (`landingdeps.go:230`) to read each cause from a real hub: a pause record, a dead owner process, a moved head, a branch behind origin, a foreign parent owner, an unreadable mode and a missing pair.
`TestMemberMayLand_LeavesOutEveryCause`, `TestMemberStands_LeavesOutEveryCause` and `TestTakeBatchEntries_TakesStandingRunsInJoinOrder` (`internal/landingshed/finalize_batch_test.go:21-191`) existed at the base and decide over hand-built facts, so none of them reaches the reads.
A broken read would land a member's work that must not land.
No Loosened-Check trailer names the deletion.

### [MEDIUM] No test of a leader whose fixer change keeps it out of batches

**Location:** `internal/loomcli/finalize_queue_batch_test.go#TestFinalizeQueue_BatchMeetsAMovingParent`

**Issue:** `ARunWithAFixerChangeLeadsNoBatch` asserted that the leader's own entry gets the failed outcome before the unlocked fix review, and that the waiter stays unlanded with no outcome.
Nothing replaced it.
`recordFixerChange` is now called only for a batch member, and `decideLead`'s rows cover only that such a leader does not lead.

### [MEDIUM] An unjudged gate mid-bisection is unpinned, and a trailer claims otherwise

**Location:** `internal/loomcli/finalize_queue_bisect_test.go#TestFinalizeQueue_BisectsAFailedBatch`

**Issue:** `bisectBatch` halts on `batchGateUnjudged` in its prefix loop (`internal/landingshed/finalize_batch.go:520`).
The deleted live row "AMemoryPressureStopMidBisectionHaltsTheLeader" was the only test of that branch.
The c6838c6ac trailer says the routing is pinned by `judgeBatchGate` and `stepAfterBisection` rows.
But `stepAfterBisection(givenUp, ended, lockFreed)` takes no unjudged input, so a regression that records an unjudged prefix as passed would go unseen and land.

### [MEDIUM] A landing commit removed from the parent is no longer driven live

**Location:** `internal/runpusher/parent_decide_test.go` and `internal/loomcli/parentpush_integration_test.go#TestParentPush_PlainRunsOnThePrime`

**Issue:** The deleted `ALandingCommitRemovedFromTheParentIsNotPushed` was the only test that reached `p.Carries("", landing.Tip)` in `pushParent`.
That read stops a push by SHA from putting a commit the parent no longer holds onto origin.
`TestDecideParentPush`'s row sets `carried` by hand.
ff03ccce1 carries no Loosened-Check trailer.

### [MEDIUM] The replaced-record read checks every replace commit

**Location:** `internal/loomcli/driftwiring.go#replacedDecisionRecord`

**Issue:** In the loop at `driftwiring.go:338-346`, `RecordsCommitIsAfter` runs for every commit whose trailer names the record, while `NewestReplacedRecordCommit` reads only the first.
The base returned at the newest naming commit.
Each extra commit is one git process.
An error on a commit that cannot change the result now fails the read.
The summary says the I/O methods behave unchanged.

### [MEDIUM] The speed targets are not met

**Location:** `_lym/landing/summary.md`

**Issue:** The goal states targets of 15 s at tier1 and 30 s at tier2.
The summary's after-figures are 30.9 s and 49.3 s at tier1, 53.2 s and 47.6 s at tier2.
The figures match the ts-loomcli gate logs at 14:45 to 14:48 UTC, which ran after the final commit.
The summary says the targets are missed, but no added entry records the parent accepting that.

### [MEDIUM] Loosened-Check trailers give no measured cause

**Location:** `internal/loomcli/finalize_queue_bisect_test.go#TestFinalizeQueue_BisectsAFailedBatch`

**Issue:** Each Loosened-Check trailer in e004b2495, 682296043 and c6838c6ac states a structural reason, such as a hub of its own or a move to tier1, and no measurement.
The rubric requires a measured cause and counts a cause that is no measurement as a finding.

### [LOW] The re-seeded arras start and resume left tier2

**Location:** `internal/loomcli/smoke_recordseedresume_test.go#runRecordSeedResume`

**Issue:** Only the tapestry case of the record-seed resume remains.
The tier1 step "a re-seeded arras run moves onto Discussion-Write and its next start commits the new seed" stops at reed Up.
So the driver at work on Discussion-Write after the start, and the resume's "already running" message, are no longer checked, and no trailer names that.

### [LOW] The llm-seeded shed step is no longer driven

**Location:** `internal/loomcli/smoke_drivingsurface_test.go#runLLMSeededStart`

**Issue:** The deleted llm driver subtest ran `lym shed step` and asserted it adds no status strand.
`runLLMSeededStart` runs only `loom step` before its start, though the file comment still claims both step verbs for every seed.
The dropped check was only about adding a strand: reed was already up from the preceding loom step.

### [LOW] loomcore's leaf rule lives only in doc.go

**Location:** `internal/loomcore/doc.go:2`

**Issue:** The packages with the same closed import set and no-I/O rule, `stopclass`, `runfsm` and `fabriccore`, each have a section in `pattern/PATTERN-leaf-packages.md`.
`loomcore` has none.

### [LOW] Comments name renamed tests

**Location:** `internal/loomcli/resumerefusal_integration_test.go:3`

**Issue:** That line names `TestLoomFailedReedUpRefuses`, and `internal/loomcli/smoke_test.go:16` names `TestLoomPreBootstrapPair`.
The diff folded both into `TestLoomVerbsOverABadReedPair`.

### [LOW] The runs hub helper describes deleted tests

**Location:** `internal/loomcli/runshub_helper_test.go:23`

**Issue:** `leftOutMemberSlugs` is documented as the leave-out batch test's members, but that test is gone and the list now only feeds the parent-push flow's run pool.
Several `runsHubStartStates` entries are copied by no remaining test.

### [LOW] beammembers tests repeat the tier1 beam test

**Location:** `internal/loomcore/beammembers_test.go#TestReceiverWorktrees`

**Issue:** `TestBeamHub_DecisionSeamsAndTheProjectRecordCommit` (`projectrecord_integration_test.go:83-114`) already asserts the member pairs chosen and the receivers of a project record and a discussion record.

### [LOW] Per-refusal and per-helper tests in runpusher

**Location:** `internal/runpusher/parent_decide_test.go#TestDroppedRefusalNamesTheRebaseAndThePushStep`

**Issue:** The parent-push flows reach `droppedRefusal`, `settleLandingOwedElsewhere` and `dropLanding` through their public surface.
That makes these two narrow tests redundant.

### [LOW] TestProducerRow repeats TestPeersVerb

**Location:** `internal/loomcore/peerrecipe_test.go#TestProducerRow`

**Issue:** `TestPeersVerb` (`peers_test.go:128-137`) pins row positions per recipe through `recipeRow`, which now delegates to `ProducerRow`.

### [LOW] A live refusal row repeats a tier0 grouping row

**Location:** `internal/loomcli/aheadawait_integration_test.go#TestAheadAwait_OverRealHub`

**Issue:** The combined own-and-hand-commit row reads no fact the other live rows miss, and its grouping is `TestHeadAheadWording`'s row OwnCommitsOverAParentCommitNameBothKinds.

### [LOW] Expected values built by the helper under test

**Location:** `internal/runpusher/parent_decide_test.go#TestDecideParentPush`

**Issue:** Two rows compare the refusal with `owned.reason` and `owned.wayForward`, which `ownerBlocker` builds, so a wording regression in `ownerBlocker` passes those rows.

### [LOW] The blast radius is narrower than the diff

**Location:** `_lym/landing/summary.md`

**Issue:** Besides the landing path, the diff rewires production code of `lym loom start`, `lym loom peers`, the decision verbs' receivers and Drift-Baseline's replaced-record read.
A break in any of them breaks loom.

## Rejected

- The code-affected-set lens rated the loomcore leaf-rule finding MEDIUM. It was kept at LOW (F11): a `doc.go` that describes its own package's imports documents that package, and no listed constraint enrolls a new package in PATTERN-leaf-packages.
- The code-tests lens's F8 (TestDisagreeingSeedRefusal) is merged into F1 and raised to BLOCKING under PATTERN-refusal-way-forward.
- The code-scope lens's claim that the shed step "brings reed up" was dropped is corrected: reed was already up from the loom step before it, so only the no-strand check was lost (F10).
