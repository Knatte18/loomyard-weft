---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/removal.go:245
    summary: A failed or refused delete of the slug's own local records branch ends the action list before the own code delete, yet the removal hands over as if done, RemovalFailure reports nothing and RemovalResult names no reason
    fix: "In internal/fabriccore/removal.go, make the own records branch delete and the own code branch delete independent: have removalOwnBranchActions return the tag alone, or the deletes as separate answers, so that Removal, on a not-done own records ref_delete, still answers the own code ref_delete before removalHandOver (for example, a removalOwnBranches step that answers the next own delete not yet in snapshot.Outcomes). In RemovalResult, set a reason for a not-done own records delete as well, in a new RemoveResult field OwnSiblingBranchKeptReason (json own_sibling_branch_kept_reason, omitempty) in internal/fabriclayout/verbresults.go, filled with cmp.Or(outcome.Produced.Refusal, outcome.Detail) as OwnBranchKeptReason is. Add a TestRemoval row in internal/fabriccore/removal_test.go: checkedOut(ownTip) with fails naming the own records ref_delete line (\"ref_delete records \"+weftBranch), wanting the own code delete and the seam still in the trace and the new reason set."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabriccli/fabric.go:1079
    summary: The lym fabric remove envelope built by removeFields drops OwnBranch and OwnBranchKeptReason, so a kept own code branch shows no reason, contrary to the change description
    fix: "In removeFields in internal/fabriccli/fabric.go, add fields[\"own_branch\"] = r.OwnBranch when r.OwnBranch != \"\", and fields[\"own_branch_kept_reason\"] = r.OwnBranchKeptReason when it is non-empty, beside the code_branch_kept_reason block (and the key F1 adds, if it lands). Add one row to TestRemoveFields in internal/fabriccli/removefields_test.go with both fields set, asserting both keys."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/handover.go:297
    summary: No test drives the engine read behind the landing-loss fix; TestHandOverFlows injects OtherLandings, so a wrong first-parent range or slug filter in readParentAhead would reset the parent off another run's landing unnoticed
    fix: "In internal/fabricengine/broadmerge_test.go, add a case to the hand-over part of TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver (or a subtest beside it): commit another run's landing on the prime's parent branch with the message built by the file's landing helper for a second slug, leave it unpushed, merge the parent into the pair, land the pair, then call fabricengine.HandOverTips and assert the parent branch's tip still holds that landing commit. Unverified: that the existing hub fixture lets a second landing commit sit unpushed on the parent before HandOverTips runs."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabriccore/removal_test.go#TestRemoval
    summary: No test pins that a failed archive tag of the slug's own records tip ends the removal before the own branches are deleted, which guards loss of the records tip
    fix: "Add a TestRemoval row in internal/fabriccore/removal_test.go: hub checkedOut(ownTip), produced colleagueProduced, fails [\"tag records archive/pair/\"+ownTip+\" \"+ownTip], wanting the trace to stop at that tag line (no own ref_delete lines, no seam) and the removal reported as ended, the way AFailedTagEndsBeforeAnyRemoval asserts it for the main archive tag."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabriccore/removal_test.go#TestRemoval
    summary: No test pins that the slug's own local code branch is kept by the unlanded-work gate with OwnBranchKeptReason set, which guards loss of unlanded commits
    fix: "Add a TestRemoval row in internal/fabriccore/removal_test.go beside ARefusedTaskBranchIsKeptAndTheSeamStillCalled: hub checkedOut(ownTip), fails [\"ref_delete code pair\"] with a refusal, wanting the seam still called, own_task_branch absent from Steps and wantResult.OwnBranchKeptReason equal to the refusal text."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/runpusher/parent.go:393
    summary: The entry asks the step that resets the parent to keep commits it did not make; the change description names the run pusher's ResetToOrigin path as still able to lose a landing made between its AheadByOnly check and the reset, and leaves it unchanged
    fix: "Close the gap between the check and the reset in payOwedSteps in internal/runpusher/parent.go: pass the parent tip the AheadByOnly check read to ResetToOrigin, and in fabricengine.ResetParentToOrigin (internal/fabricengine/destroy.go) re-read the branch tip and refuse the reset when it differs from that tip, so a landing made in the gap is kept and the next pass judges again. Update the ParentDeps.ResetToOrigin signature and its seam in internal/runpusher/parentseams.go to match. Unverified: whether internal/parentlock offers a lock the pusher may hold across both steps instead, which would close the gap fully."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The door is two-way although the diff deletes branches locally and on origin, and the blast radius fabric names less than it can break: branches on the shared origin and the parent branch's hand-over"
    fix: "In the change description's ## Merge danger section, set the line to **Door:** one-way, since the removal now deletes the slug's own records and code branches locally and pushes their deletion to origin, and set **Blast radius:** origin."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#One repository handle per run listing
    summary: The entry asks for CPU-seconds and git process count before and after; the report gives no git process count for either side
    fix: "The run's parent decides: either accept the figures without a git process count, or have the git processes counted for the three before calls with the installed binary and the three after calls with a build of the task branch's HEAD, as the added decision runs them (for example by counting git execs under strace -f -e trace=execve -c, or by the logger's spawn records), and add a column to the table. The figure needs a build of the task branch and the installed binary, which the fixer cannot take."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#One repository handle per run listing
    summary: The claim that /usr/bin/time counts the lym process alone and not the git processes it starts is wrong, since on Linux the rusage time reports includes every descendant the child waited for, and lym waits on its git children
    fix: "Replace the sentence \"`/usr/bin/time` counts this process alone and not the git processes it starts.\" with \"The CPU figures include the git processes lym starts and waits for.\""
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/removal.go:284
    summary: The own records tip is tagged after the worktree removals, so a failed own tag ends the removal with the colleague's worktrees and local branches gone and the colleague's records branch on origin never handed over; a re-run reads only the own branches and never reaches it
    fix: "Emit the own records tag in removalWorktreeActions in internal/fabriccore/removal.go, right after the main archive tag, so its failure ends the removal before any worktree removal, as a failed main tag does; drop the tag from removalOwnBranchActions. In isOwnBranchAction, recognise the own tag by its target instead of its position: outside local mode Ref equal to fabriclayout.ArchiveTagName(facts.Slug, facts.OwnRecordsTip), in local mode Local set and SHA equal to facts.OwnRecordsTip; keep the existing ActionTag handling of Removal for a failed tag in that list. Update checkedOutTrace in removal_test.go to place the own tag line after tagArchive."
  - id: F11
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/fabricengine/remove.go:487
    summary: A checked-out colleague branch whose last segment equals the slug, such as knut/<slug>, reads as the pair's own, so the removal hands its origin delete over (kept only while unlanded) and leaves the slug's real own branches behind
    fix: "The author decides: accept this gap, since SlugOfBranch reads any branch through its last slash as the slug to recognise pairs made under another machine's prefix; or build the distinction in inspectPair in internal/fabricengine/remove.go by treating the warp branch as the pair's own only when slices.Contains(pairBranchNames(t.cfg, slug), warpBranch) or its records branch exists locally or on origin, and otherwise taking the own-branch path."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccore/teardownjob.go:190
    summary: PendingTeardownOf drops the follow-up job, so its doc comment that the record keeps the tips the job tagged locally no longer holds, and an unfinished hand-off's listed way forward names only the main records tip
    fix: "In PendingTeardownOf in internal/fabriccore/teardownjob.go, keep the follow-up's tagged tip: add a field ThenWeftTip (json then_weft_tip, omitempty) to fabriclayout.PendingTeardown in internal/fabriclayout/origintypes.go, set it from job.Then.WeftTip when job.Then is non-nil, and in pendingTeardownRecords in internal/fabricengine/pendingteardown.go name a push for it beside record.WeftTip when no way forward is recorded. Unverified: how fabriccore.PendingWayForward renders a second push; read it before changing its arguments."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/doc.go:57
    summary: The Remove documentation and the remove help text do not say that a pair left on another slug's branch also loses the slug's own branches, nor name the new envelope keys
    fix: "In the Remove section of internal/fabriccli/doc.go and the remove command's help text in internal/fabriccli/fabric.go, add one sentence: a pair a checkout left on another slug's branch also has the slug's own records tip archived and its own code and records branches deleted, locally and with --remote on origin, while the branch it stood on is deleted locally alone; name own_branch and own_branch_kept_reason where the other envelope keys are named."
---

### [MEDIUM] A failed own records branch delete is swallowed and skips the own code delete

**Location:** internal/fabriccore/removal.go:245

**Issue:** `removalOwnBranchActions` returns the own tag and both own deletes as one list, and the executor stops a list at its first failed action.
A refused or failed `ref_delete` of the own records branch then leaves the own code delete unrun.
`Removal` sees an own action last and goes to `removalHandOver`.
`RemovalFailure` treats any `ref_delete` as no failure, and `RemovalResult` fills `OwnBranchKeptReason` for the code store alone.
The removal reports success with both own branches standing and no reason given, while `Then.DeleteTaskOnOrigin` still asks origin to delete the own code branch.

### [MEDIUM] The remove envelope drops the own branch fields

**Location:** internal/fabriccli/fabric.go:1079

**Issue:** `removeFields` maps each `RemoveResult` field by hand and maps neither `OwnBranch` nor `OwnBranchKeptReason`.
The change description says `RemoveResult` reports `own_branch` and `own_branch_kept_reason`, but `lym fabric remove` prints neither.
An own code branch kept by the unlanded-work gate leaves no trace in the command's output.

### [MEDIUM] The engine read of other runs' landings has no test

**Location:** internal/fabricengine/handover.go:297

**Issue:** The fix rests on `readParentAhead` reading the parent's first-parent commits over `Upstream..Tip` and filtering them by `h.req.Slug`.
`TestHandOverFlows/AnotherRunsLandingThePairMergedInIsLeftAlone` sets `OtherLandings` by hand, and `TestOtherRunLandings` tests the filter alone.
No test drives the hand-over with another run's unpushed landing on the parent, so a wrong range or slug brings the data loss of the incident back with every test green.

### [MEDIUM] No test of a failed own records tag

**Location:** internal/fabriccore/removal_test.go#TestRemoval

**Issue:** The branch in `Removal` that ends the removal on a failed own tag guards the records tip against deletion before it is archived.
`AFailedTagEndsBeforeAnyRemoval` covers only the main archive tag, so nothing fails if the own-tag branch is dropped.

### [MEDIUM] No test of the own code branch kept by the gate

**Location:** internal/fabriccore/removal_test.go#TestRemoval

**Issue:** The own code delete carries `DirtyUnlandedWork`, and `RemovalResult` fills `OwnBranchKeptReason` from its refusal.
No row refuses `ref_delete code pair`, so neither the gate on the own branch nor the reported reason is pinned.

### [MEDIUM] The run pusher's reset path still loses a landing made in its gap

**Location:** internal/runpusher/parent.go:393

**Issue:** The entry asks to find the step that resets the parent off another run's landing and make it keep commits it did not make.
The change description admits the resetting process of the incident is not established.
It names `payOwedSteps` as a second reset path that checks `AheadByOnly` and then calls `ResetToOrigin`, which resets to the upstream SHA, with no lock between them, so a landing made in that gap is lost.
It then leaves that path as it was, and no added decision licenses leaving it.

### [MEDIUM] Merge danger calls a deleting change two-way

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** The diff now deletes the slug's own records and code branches locally and hands their deletion on origin to the teardown child.
The rubric makes a `two-way` door a finding when the diff deletes data or pushes outward.
The blast radius `fabric` leaves out the shared origin, whose branches a wrong removal deletes, and the parent branch's hand-over the diff changes.

### [MEDIUM] No git process count in the run listing measurement

**Location:** _lym/landing/summary.md#One repository handle per run listing

**Issue:** The entry asks for CPU-seconds and git process count before and after, as the hub-services profile took them.
The table gives CPU, wall time, RSS and load only.
The count needs calls of the installed binary and a build of the branch, which only the run's parent can have taken, so the choice is the parent's.

### [LOW] Wrong claim about what /usr/bin/time counts

**Location:** _lym/landing/summary.md#One repository handle per run listing

**Issue:** On Linux the resource usage `wait4` returns for the timed child includes every descendant that child waited for.
lym waits on the git processes it starts, so their CPU is in the figures, contrary to the description's sentence.

### [LOW] The own records tag runs after the worktrees are gone

**Location:** internal/fabriccore/removal.go:284

**Issue:** The own tag is answered after the worktree removals and the local task branch delete.
When it fails, the removal ends without the hand-over, so the colleague's records branch on origin is never handed for deletion.
A re-run's `inspectPair` falls back to the own branch names, so it never reaches that branch again.

### [LOW] A colleague branch ending in the slug reads as the pair's own

**Location:** internal/fabricengine/remove.go:487

**Issue:** `SlugOfBranch` trims a branch through its last `/`, so a colleague's `knut/<slug>` passes the new check as the pair's own.
The removal then sets `DeleteTaskOnOrigin` on it, guarded only by the landed check, and skips the slug's real own branches.
The behaviour predates the diff, but the diff's check is where the entry's "never deletes a code branch the pair did not make" is decided.

### [LOW] The pending-teardown record leaves out the follow-up's tip

**Location:** internal/fabriccore/teardownjob.go:190

**Issue:** `PendingTeardownOf` copies the top-level job alone, while its comment says the record keeps the tips the job tagged locally.
An unfinished hand-off's listed way forward names a push of the main tip only.
No data is lost, since a later teardown pushes every local archive tag of the slug.

### [LOW] Remove documentation leaves out the own-branch removal

**Location:** internal/fabriccli/doc.go:57

**Issue:** The Remove section and the help text list the outcomes and envelope keys of a removal, but not the deletion of the slug's own branches after a checkout or the new keys.

## Rejected

- Code-scope's LOW finding that the handle was built without the measurement showing handle setup: the entry names the change and its call sites, and figures that neither show nor rule out a saving leave building it within the entry's scope.
- Code-correctness's NIT that `RemovalResult` names no own archive tag: the tag name follows from the slug and the own records tip, and no reader of the result needs it.
- The switch to `reflect.DeepEqual` in `removal_test.go` as a loosened check: it compares the pointed-to job, so the comparison stays exact.
- `RepoHandles` returning stale refs or objects within a listing: refs are read afresh on every call, and `readGoGit` reindexes on a changed pack fingerprint; both listings are built per call in `battencli/dobbyreads.go`.
