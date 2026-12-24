---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: open
  - id: F6
    status: resolved
  - id: F7
    status: resolved
findings:
  - id: F8
    severity: BLOCKING
    class: consistency
    location: internal/boardengine/runlock_test.go:231
    summary: "The new cleared-status row fills the RunUnfinished seam with a closure that always answers true, a hand-written stand-in for hubboard's read of the run record, which PATTERN-test-stand-ins forbids, and the real read in internal/hubboard/rununfinished.go has no test"
    fix: "In internal/boardengine/runlock_test.go remove the row \"set-status to draft by a user after a null while the run goes on\", the clearedUnderRun field with its comment, the block that clears the status for it, and its part of the writer's config, so the writer is built only for a non-empty tc.strand as before the change. Put the case where the real modules run: in internal/battencli/cancelflow_integration_test.go (package battencli, tier1), in the part of TestBattenCancelFlowAcrossEveryRunShapeOverOneHub that seeds the slug `deleted` with seedCancelRun at Worktree-Create in StateBlocked. Right after its board.SetStatus(deleted, nil) and before the os.RemoveAll of the run directory, load hubboard.Config(h.Location), open boardengine.New over it, call SetStatusReleasingProject(deleted, &draft) with draft := boardengine.StatusDraft, and require an error that errors.As matches as *boardengine.RunDraftError; then require through boardStatusOf that the entry still has a nil status. Add no new top-level test. hubboard does not depend on battencli, so the import makes no cycle. Run it with lym gate test --tier tier1 on ./internal/battencli. Unverified: that the moved assertion fails once cfg.RunUnfinished is taken out of setLayoutSeams; check it by removing that line once. Also unverified: that hubboard.Config loads over this fixture's prime location, since no test calls it today."
  - id: F9
    severity: LOW
    class: design
    carries: F5
    location: internal/boardengine/ownerplan.go:85
    summary: "The Worktree-Create row's second claim still pulls the board and writes the run status over a draft that another machine pushed first, so that machine's set-status answered ok while the run goes on; the parent ruled this in scope"
    fix: "Three changes. (1) In planOwnerWrite, in the case req.Claim != \"\", leave an entry for which isDraftTask reports true unwritten and report its slug to the caller. Carry it in a new field of OwnerWrite in internal/boardengine/ownerset.go, such as Draft []string with a comment saying it lists the draft tasks a claim left alone; writeOwners and SetOwners pass it through as they pass lost, and the write closure resets it on each run. A draft beam project is still claimed, as ClaimRunStart does. (2) In claimBoardEntry in internal/battencli/owner.go, when the returned Draft holds slug, return an error saying the task was set to draft while its run was being started, with the same way forward claimFreshStart names: the release, then lym batten run. (3) The refused row halts, and the status seam then writes the halted run status through SetBoardStatus in battenCommitStatusDeps in internal/battencli/commitstatus.go, whose SetRunStatus writes over any draft. In that closure, when boardengine.RunStatusProducer(&status) gives battenrecipe.NameWorktreeCreate, call board.ClaimRunStart(runID, status) and return only its error, which leaves a draft task standing; every other row keeps SetRunStatus. Extend the claim rows of internal/boardengine/ownerplan_test.go with a draft task that a claim leaves unwritten and reports, and add no new test function. Update the comments of OwnerRequest.Claim, SetOwners, planOwnerWrite, claimBoardEntry and SetBoardStatus where they state what a claim writes. Unverified: that no flow test files a draft task and expects the row's claim to take it."
  - id: F10
    severity: LOW
    class: design
    carries: F2
    location: internal/boardengine/runlock.go:213
    summary: "RunDraftError now words the pause right, but for an entry whose status was cleared or replaced by another word it still says the cancel leaves the entry a draft, which is false: clearRunClaim writes a draft only over a run status, so the entry stays released"
    fix: "In RunDraftError.Error, choose the text about the cancel's result by IsRunStatus(&e.Status). For a run status keep \"which leaves the entry a draft\". For any other status say that the cancel leaves the entry's status as it is, so set the entry to draft again once the cancel is done. The second write then passes, since hubboard's runUnfinished reports a cancelled run as ended. Bring the Error doc comment in line: it names the cancel, and for an entry with no run status also the draft to set after it. Do not change clearRunClaim in internal/battencli/cancelcmd.go, whose rule that other statuses stay is pinned by its own table test. Add no test for the wording."
---

Round 2, incremental.
I read the whole diff, the callers of the changed functions, the cancel and the status seam.
`lym gate test` over `./internal/battencli ./internal/boardengine ./internal/hubboard ./internal/shedverbs` ran tier0 on this tree: 1724 passed, 0 failed, 7 skipped.
No tier1 test was run.

### [BLOCKING] The cleared-status row scripts another module's answer

**Location:** `internal/boardengine/runlock_test.go:231`

**Issue:** `config.RunUnfinished = func(string) bool { return true }` fills a seam that `internal/hubboard/layoutseams.go` fills in production, with a read of the run's status file.
`PATTERN-test-stand-ins` names this case: "a function in a seam field" is a stand-in, and "when another module fills the seam in production, the fake simulates that module."
None of the listed exceptions fits, since the closure answers for one particular module.

The row also proves little of what it names.
The behaviour depends on `runUnfinished` finding the prime, reading the right file and judging its state, and `internal/hubboard` has no test file.
If that read broke, a draft after a null would answer ok again with every test green.
A flow in `internal/battencli` already seeds a real run record over a real hub and clears its board status, so the real path can be driven there with a few lines.

### [LOW] The second claim writes over a draft from another machine

**Location:** `internal/boardengine/ownerplan.go:85`

**Issue:** Carried from F5, which the parent ruled in scope, and the code is unchanged.
`claimBoardEntry` calls `SetOwners`, which pulls the Bolt and then runs `planOwnerWrite`.
When origin holds a draft pushed since the merge base, the replay keeps origin's draft and reports the local start claim lost.
The claim case then sets `entry.Status` with no look at what stands there, so the run status replaces the draft and the run goes on.
The board entry asks that "In no case does the call answer ok while the run goes on."

The halt needs the same care.
A row refused at Worktree-Create makes a halted transition, whose board write goes through `SetRunStatus` and admits every entry, so refusing the claim alone would still lose the draft.

### [LOW] The refusal promises a draft the cancel does not write

**Location:** `internal/boardengine/runlock.go:213`

**Issue:** Carried from F2.
The part about the pause is fixed: the message says that it needs the run's pair, and that a run still at Worktree-Create takes it only once the pair is made.
The fix for F3 added a new state to the same message, an entry whose status was cleared or replaced by another word.
For it the text still ends "which leaves the entry a draft".
`clearRunClaim` returns without a write unless the status is a run status, so after that cancel the entry is still released.
The kept record of the cancelled run holds a new start for as long as it stands.
Once `lym batten cancel <slug> --remove` deletes the record, nothing holds the task back, although the caller was told that it is a draft.

## Focus verdicts

- **`checkRunDrafts` and a cleared status:** not a defect in the code.
  A draft after a null or another word is refused while the run's record is neither done nor cancelled.
  The read resolves the prime from any worktree of the hub through `hubgeom.PrimeWithoutGit`.
  An absent status file reads as no run, and an unreadable file or an unresolved prime reads as a run.
  Reading without the status lock is right, since a start holds that lock while it waits for the board's write lock.
- **`RunDraftError` per state:** one state is wrong, carried as F10.
  The text for a done entry and the text for a run with no pair hold.
- **`ClaimStart` in the start test:** it meets the pattern, since the closure records the call and passes it to a real board.
  Read from the code, the test would fail without the claim in `seedAbsentStatus`: the first hook would then not be refused.
  I did not run that mutation.
- **A failed status write after the claim:** not a defect.
  The entry stays claimed with no status, the error names the re-run and the cancel, and both work from that state.
- **The claim after a pull:** a gap, carried as F9.
  The change description names it as left alone, but the decision record holds no entry or ruling that accepts it, and the parent ruled it in scope.

## Rejected

- The window between the board claim and the write of the status file, in which a null and then a draft would both pass:
  it needs two board writes within one local file write.
- `releaseCommand` as the expected text in `internal/battencli/predrive_test.go`:
  the test shares that helper with the code, but the finding is not BLOCKING, so an incremental round does not raise it.
