---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    location: internal/fabricengine/removeremote_integration_test.go:25
    summary: "The part's fabric test code grows (fabriccore +1573, fabricengine +851 and -1990) although the added entry and the acceptance criterion require it to shrink"
    fix: "Delete the engine tests another test already holds, starting with TestRemove_RemoteTrueDeletesWeftBranchOnRemote (TestRemove_Snapshot asserts the origin records branch gone and the remote_branch_deleted line), TestRemove_NoOriginSkipsArchiveAndCompletes (TestRemoval row NoOriginSkipsTheArchiveWithItsReason) and TestRemove_ArchivesWeftTipBeforeTeardown (TestRemove_Snapshot and the TestTeardownChild row without the delete verdicts). Those three do not close the gap, so then judge every other test of this concern, kept or added, core tables included, delete each that guards no rule of its own, and collapse the repeated snapshot hooks in export_test.go, until git diff --numstat over the range shows fewer fabric test lines than at the base. Add the coverage the other findings ask for as assertions or rows in existing tests. Each commit that deletes a test lists it with its holder, adds a Loosened-Check trailer where the test existed at the base, and states for each kept test of the concern the rule it alone guards. If the part still grows once no test can go without losing a rule, report that figure to the run's parent."
    origin: lens:code-scope
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/fabricengine/remove.go:724
    summary: "A transport failure of a teardown's origin read now returns a text-only error, so shedtransient no longer classes it as a git transport failure"
    fix: "Keep the original error in the engine and return it wherever a ReadFailure ends a verb. In removeRun.read, store the error of originPairBranch on the run; in removeRun.refusals, return that stored error for RemoveRefusalOriginUnread instead of removeRefusalError(refusal). In remoteteardown.go, have teardownRun.read store the inner error of a failed field; pushOwedTagsByRule then returns fmt.Errorf(\"%w: %w\", ErrArchiveFailed, storedErr) in place of errors.New(failure.Detail), and runRemoteTeardown does the same when the archive error comes from a read failure. The texts stay as they are. Assert gitexec.IsTransportFailure on the returned error in an existing broken-origin test."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/fabricengine/remove.go:397
    summary: "A removal outside local mode now reads the records tip before the commit as well as after it, one more git process than before, and the first value is never used"
    fix: "Remove the readRecordsTip call at the end of removeRun.readUnderLock (return nil there); readCommitted already calls it after the commit and fills RecordsHasOrigin, RecordsOriginError and RecordsTip, which only the actions after the commit read. This also keeps a failed tip read from ending the removal before the pending records are committed. Card 03 lists the tip among the under-lock facts, but D2 forbids a verb starting more git processes than before."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/fabricengine/remove_finish_integration_test.go:193
    summary: "No test fails if Remove stops copying the child's kept-on-origin note into RemoteSkippedReason or its origin tag into OriginArchiveTag, both asserted by deleted tests"
    fix: "Extend existing engine tests of Remove. Add to TestRemove_ArchivesAndDeletesSiblingBranchOnlyOnOrigin a row with remote=false that asserts RemoteSkippedReason is the kept-on-origin note, and add to TestRemove_LeasedWeftDelete a row that moves origin's records branch with pushCommitToOrigin before Remove and asserts res.OriginArchiveTag equals fabriclayout.ArchiveTagName(slug, originTip)."
    origin: lens:code-tests
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/fabricengine/prune_dirty_integration_test.go:55
    summary: "No test above the core fails if readPrune never fills PairSlugs, which silently drops the report of a stray directory at a pair's task path; the test that held it was deleted"
    fix: "In TestPrune_ProtectsDirtyWeftWorktreeUntilForced, plant a plain directory at another pair slug's task worktree path before PruneSnapshotForTest, assert snapshot.Prune.PairSlugs holds it and snapshot.Phases equals the pre-lock phase alone, and assert Prune returns an Unowned entry for it with the directory left on disk."
    origin: lens:code-tests
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/fabricengine/remoteteardown_integration_test.go:315
    summary: "No test fails if a refused records branch push starts failing the teardown, since the only engine test that refused one was deleted"
    fix: "Add a subtest to TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock that installs an update hook on RecordsBare refusing refs/heads/<records branch> (the deleted installUpdateHook helper, restored in this file) and asserts RunRemoteTeardownForTest returns no error and origin holds the archive tag at the tip."
    origin: lens:code-tests
  - id: F7
    severity: MEDIUM
    class: design
    location: internal/fabricengine/ownerarchive_integration_test.go:90
    summary: "No test fails if ReadOwnerArchives stops dropping a tag origin's branch contains, or judges records tags against the code branch name; the rows that held both were deleted"
    fix: "Restore to the TestReadOwnerArchives table one row whose records tip is pushed to its records branch after the archive and asserts the tag is not listed, and one row whose records tip is pushed to origin under the code branch name only and asserts it is still listed. Together they pin the containment read and the records side's branch name."
    origin: lens:code-tests
  - id: F8
    severity: MEDIUM
    class: consistency
    location: internal/fabricengine/cleanupremote_integration_test.go:1
    summary: "Commits a9fd17f9e, 3c3b94250 and 4837d7fef remove tests that exist at the base, with their assertions, and no commit carries a Loosened-Check trailer for them"
    fix: "Add to a commit of the range one Loosened-Check trailer for each base test those three commits removed (the TestCleanup_*, TestCleanupRemoteWarp_* and TestPrune_* names their messages list), each naming a measured cause, such as the process or hub count the test cost against the tier0 row that holds the rule. A test whose assertion another test file holds on the same behaviour, no looser, needs none."
    origin: handler
  - id: F9
    severity: MEDIUM
    class: scope
    location: internal/fabricengine/pendingteardown.go:75
    summary: "The goal moves the rules of pendingteardown to the core, but the gone-pair settle's rule stays in the engine with no tier0 row"
    fix: "Add a rule in internal/fabriccore over facts for the settle (record present, PairFacts, the name origin holds) that answers nothing for a missing record or a pair with a part left, and otherwise lists the owed-tag-push seam call and then ActionPendingClear, with the result's step and stray path built in the core. Run it from SettleGonePairTeardown through runRule, and cover it with a tier0 table including a failed push that clears nothing. Keep the lock and the git reads in the engine."
    origin: lens:code-scope
  - id: F10
    severity: LOW
    class: design
    location: internal/fabricengine/remove.go:326
    summary: "The merge probes now run before the nothing-remains and origin check, so a corrupt merge record elsewhere in the hub replaces ErrPairNotFound"
    fix: "Give the merge probes their own field. RefuseRemoval in internal/fabriccore asks for it only after the prime, origin and not-found cases pass, and readPair stops calling mergeBlocksMutation and mergeSourceInFlight; update TestRefuseRemoval's expected reads."
    origin: lens:code-correctness
  - id: F11
    severity: LOW
    class: design
    location: internal/fabricengine/prune.go:69
    summary: "An applying prune whose hub directory read fails no longer regenerates the workspace file, as it did before"
    fix: "Register the deferred regenerateAfterVerb after the worktree list succeeds and before the hub directory is read, for example by calling List in Prune and passing its entries to readPrune."
    origin: lens:code-correctness
  - id: F12
    severity: LOW
    class: design
    location: internal/fabricengine/cleanupremotewarp.go:166
    summary: "The remote-warp reader runs the landed check on the empty reread after the seam call, so the rule's phase request for that verdict is never made in production"
    fix: "In remoteWarpRun.read, use the fields argument: make the landed-verdict case apply only when fields is non-empty, so the empty reread after the seam call reads nothing and the rule's PhaseUnderLock request with FieldRemoteWarp performs the read, as TestRemoteWarpSweep walks it."
    origin: handler
  - id: F13
    severity: LOW
    class: design
    location: internal/fabriccore/teardownchild_test.go:213
    summary: "No row covers that a discard leaves its own task tip's tag out of the owed pushes"
    fix: "In the row ADiscardPushesTheOwedTagsAndThenCallsItsSeam, give the code side the task tip's archive tag besides the earlier tag; the expected walk stays the same."
    origin: lens:code-tests
  - id: F14
    severity: LOW
    class: design
    location: internal/fabriccore/cleanup_test.go:66
    summary: "The tier0 walks of cleanup, the remote-warp sweep and prune accept any requested phase, so those verbs' phase requests are unasserted"
    fix: "Have walkCleanup and walkRemoteWarp record each requested phase and its fields in the trace or fail on an unexpected one, and have TestPruneEntries start from an empty snapshot and assert the first answer is PhasePreLock with FieldPrune."
    origin: lens:code-tests
  - id: F15
    severity: NIT
    class: consistency
    location: internal/fabricengine/remove_weftprobe_test.go:18
    summary: "Two kept tests are still named after removed functions, refuseDirtyWeftWorktree and failedRemoteSteps"
    fix: "Rename TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal to TestSiblingDirtOutsideRecords_AbsentHasNone, and TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination in remoteteardown_namespace_integration_test.go to TestArchiveTagPushOf_NamesTheStoresDestination."
    origin: lens:code-affected-set
  - id: F16
    severity: NIT
    class: consistency
    location: internal/fabricengine/remove.go:593
    summary: "setAsideWeftTip's hasBranch parameter is dead, its only caller passing true"
    fix: "Drop the parameter, its early return and the doc comment sentence about a pair with no local weft branch, and update the call in tagRecordsTip."
    origin: lens:code-affected-set
  - id: F17
    severity: NIT
    class: consistency
    location: internal/fabricengine/livestate_verbs_test.go:542
    summary: "A comment cites applyStalePairProtection at prune.go:206-224, which the diff moved"
    fix: "Drop the line numbers and cite applyStalePairProtection by name alone."
    origin: lens:code-affected-set
---

### [BLOCKING] The part's test code grows instead of shrinking

**Location:** `internal/fabricengine/removeremote_integration_test.go:25`, and the concern's tests in `internal/fabriccore` and `internal/fabricengine`

**Issue:** `git diff --numstat` over the range shows test files at 2476 lines added and 1991 deleted.
`internal/fabriccore` adds 1573 and `internal/fabricengine` adds 851 and deletes 1990, so fabric's own test code gains about 430 lines.
The added entry "The restructure cuts fabric's test code" says review raises a part whose test code grows or barely shrinks, and an acceptance criterion repeats it.
Some kept tests repeat rules now held elsewhere, and many kept tests of the concern have no stated rule they alone guard in any commit of the range.

### [MEDIUM] A transport failure loses its error chain

**Location:** `internal/fabricengine/remove.go:724`, `internal/fabricengine/remoteteardown.go:127`

**Issue:** `runRule` keeps only the text of a transport read failure, and the verbs rebuild the error with `errors.New`.
`shedtransient.Class` finds a transport failure through `gitexec.IsTransportFailure`, which needs the `*gitexec.GitError` in the chain.
A removal of a pair only origin holds, or a gone-pair settle, against an unreachable origin therefore stops as a hard failure where it was transient before (D5).

### [MEDIUM] A removal starts one more git process than before

**Location:** `internal/fabricengine/remove.go:397`

**Issue:** `readUnderLock` calls `readRecordsTip`, which runs `git for-each-ref` through `localBranchTip`, and `readCommitted` calls it again after the commit.
The base read the tip once, after the commit.
No rule reads the first value, and D2 says no verb starts more git processes on any path.

### [MEDIUM] Two result fields of Remove lost their only test

**Location:** `internal/fabricengine/remove_finish_integration_test.go:193`

**Issue:** The deleted `TestRemove_KeepsOriginOnlySiblingBranchWithoutRemote` and two rows of `TestRemove_ArchiveOrder` asserted `RemoteSkippedReason` and `OriginArchiveTag` on `Remove`'s result.
The named successors stop at the core's `TeardownOutcome`, and no engine test asserts the mapping in `removePair`.

### [MEDIUM] Prune's stray-directory read has no test

**Location:** `internal/fabricengine/prune_dirty_integration_test.go:55`

**Issue:** `TestPrune_ReportsANonWorktreeDirectoryAtAPairPath` was deleted as held by `TestPruneEntries`, which supplies `PairSlugs` itself.
The prune seam test asserts neither `PairSlugs` nor the phases read.

### [MEDIUM] A refused records branch push is untested over git

**Location:** `internal/fabricengine/remoteteardown_integration_test.go:315`

**Issue:** The rule that such a push never fails the teardown now also depends on `ActionPush`'s runner being the one runner not wrapped in `keep`.
The row `RefusedBranchPushNeverFailsTheRemoval` was deleted, and the trailer for it cites only tier0 order rows, which cannot see the runner.

### [MEDIUM] The owner archive listing lost its containment and branch-name checks

**Location:** `internal/fabricengine/ownerarchive_integration_test.go:90`

**Issue:** No remaining test holds a tag that origin's branch contains, or tells the records branch name from the code branch name.
`TestOwnerArchiveRules` takes booleans, and the one-repository hub test uses only unpushed tips, which are listed under either branch.

### [MEDIUM] Removed base tests with no Loosened-Check trailer

**Location:** `internal/fabricengine/cleanupremote_integration_test.go:1`

**Issue:** The commits of cards 4, 5 and 6 delete tests that exist at the review base and name their holders, mostly tier0 core rows over made-up facts.
None carries a `Loosened-Check:` trailer, and the two `(fix)` commits have empty bodies.

### [MEDIUM] The gone-pair settle's rule stayed in the engine

**Location:** `internal/fabricengine/pendingteardown.go:75`

**Issue:** The goal moves the rules of pending teardown into the core.
Only `PendingTeardownOf` and `PendingWayForward` moved.
When the settle acts, that it pushes owed tags before clearing the record, and what it reports are still decided in the engine, and no tier0 row covers them.

### [LOW] Merge probes run ahead of the not-found refusal

**Location:** `internal/fabricengine/remove.go:326`

**Issue:** `readPair` reads every merge record before origin is asked.
The base refused a pair of which nothing remains without reading them, so an unreadable record now replaces `ErrPairNotFound` (D2, D5).

### [LOW] A failed hub read no longer regenerates the workspace

**Location:** `internal/fabricengine/prune.go:69`

**Issue:** The base registered the deferred regeneration before reading the hub directory.
The new code reads the directory inside `readPrune`, ahead of the defer (D5).

### [LOW] The landed verdict is read without being asked for

**Location:** `internal/fabricengine/cleanupremotewarp.go:166`

**Issue:** The seam-call answer names no `Reread`, yet the reader ignores its fields argument and runs the landed check on that call.
The rule's own phase request for the verdict, which the tier0 walk exercises, never happens.

### [LOW] The discard's own tag has no row

**Location:** `internal/fabriccore/teardownchild_test.go:213`

**Issue:** The discard row's local tags hold only an earlier tag, so the `TaskTip` case of `owedTags` is never exercised.

### [LOW] Phase requests unasserted for three verbs

**Location:** `internal/fabriccore/cleanup_test.go:66`

**Issue:** The acceptance criterion asks the tier0 tables to cover each moved verb's phase requests.
These walks append whatever phase is asked, and `TestPruneEntries` pre-seeds the phase.

### [NIT] Test names of removed functions

**Location:** `internal/fabricengine/remove_weftprobe_test.go:18`

**Issue:** The names no longer match the functions the tests call.

### [NIT] Dead parameter

**Location:** `internal/fabricengine/remove.go:593`

**Issue:** The rule lists the set-aside tag only when the sibling branch exists, so the `!hasBranch` path is unreachable.

### [NIT] Stale line citation

**Location:** `internal/fabricengine/livestate_verbs_test.go:542`

**Issue:** The cited lines no longer hold the function.

## Rejected

- `pushRecordsBranch` returns a layout-read error that `teardownStopped` ignores, where the base stopped the archive: the layout was already read and cached by the earlier origin read of the same store, so the path is not reachable in practice.
- Kept tests of the concern without a stated rule (code-scope finding 2): folded into F1, whose fix asks for each rule.
