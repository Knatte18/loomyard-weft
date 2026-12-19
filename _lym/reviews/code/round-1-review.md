---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/shedrecipe/entries_gate.go:314
    summary: Only the loom shedrecipe verify gate merges the parent; the run's other verify steps still halt on a budget-only result behind its baselines with no merge attempt
    fix: "Give the run's other verify steps the same merge-then-arrive-again on a budget-only result with BudgetBaselinesBehind set. In internal/weaverengine/verify.go:227-228 (the plan-level verify, which returns Halts: true with budgetFindings) and internal/weaverengine/strand.go:194-195, merge the parent once and verify again before halting. Do the same in internal/websterengine/verifygate.go, where failBudget is returned at :607 and :650, and in the guard pass built at internal/shedrecipe/entries_gatefixer.go:191, which now passes nil. For each such site, take a told merge seam filled from landingshed.MergeParentIntoWork, the way entries_gate.go:314-320 fills loomshed.ParentMerge. Halt as today when the merge is refused, when it leaves HEAD's tree as it was, or when the finding still stands. For the PR-Review and Finalize gates in internal/landingshed/verifygate.go (:539, :561-562) and finalize_batch.go:179, check first whether a parent merge-in already runs before their verify. Where one does, the halt is already the record's halt after the merge; state that in the change description instead of wiring a second merge. Unverified: whether each webster and weaver site can reach the run's landing deps, and whether a merge in the middle of a batch is safe, which the change description doubts. If a site cannot take the merge safely, dispute this finding for that site, naming why, so the parent can rule on it."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomshed/verifygate_integration_test.go:128
    summary: The new subtest hand-writes the ParentMerge seam that only landingshed.MergeParentIntoWork fills in production, a stand-in PATTERN-test-stand-ins forbids, and MergeParentIntoWork itself runs in no test
    fix: "Drive the real merge, not a hand-written ParentMerge. Remove the hand-written mergeParent closure and its made-up refusal string from the new subtest. Cover the merge-and-arrive-again flow in a test that builds the gate through shedrecipe's verify gate entry, which wires landingshed.MergeParentIntoWork over Env.Landing. Give it a real task worktree whose parent branch holds a commit the task lacks, and assert the same outcomes the subtest asserts now. Provoke the refusal through real state, for example an uncommitted change made before the merge, or a conflict the resolver cannot settle, never through a scripted string. Unverified: whether internal/testkit/envkit's LandingDeps (envkit.go:531) builds a landingshed.Deps with a parent branch and a real fabric that MergeParentIntoWork can merge from. If it does not, extend that kit through landingshed's real code. Unverified: that the moved test still fails once the merge-and-arrive-again branch at verifygate.go:263-276 is broken."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/parentmerge.go:175
    summary: A paused parent lock wait inside the gate is swallowed; the halt says the pause is cleared and resume waits in the queue, but pause_after stays set, so a resume while the lock is held halts again at once
    fix: "Make the paused-wait halt of this path true. Today MergeParentIntoWork drops parentlock.ErrPaused and returns the guard's reason, which says \"that pause is now cleared; way forward: run \\\"lym loom resume\\\", which waits in the queue again\" (parentguard.go:117-119). The verify gate then fails terminally with no ClearPauseAfter, unlike lockEnding (stuck.go:79-81) and dependencyawait.go:195-198. Two ways close it. Preferred: spend the pause the way the other callers do. Let the gate's halt carry ClearPauseAfter, for example by returning ErrPaused through ParentMerge to loomshed, which already imports parentlock in dependencyawait.go, and mapping it to a halt that spends the pause. Unverified: whether shuttleengine.GateResult or the shed row around the gate can carry ClearPauseAfter; I did not read that path. If it cannot, take the other way: on ErrPaused, have MergeParentIntoWork return a reason of its own that says the pause still stands, and name the verb that clears it before \"lym loom resume\". Unverified: the name of that verb, which internal/shedverbs/pause.go holds."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/loomshed/verifygate.go:268
    summary: After the gate has merged the parent, its findings still give the way forward to send the run back to merge its parent branch, a step it just took
    fix: "In NewVerifyGate, render the findings without the merge advice once the merge has been made. Do this on the unchanged-tree path, where mergeParentForBaselines returns merged false with no refusal, and on the second arrival, where mayMerge is false after a merge. Build verifyFailureFindings from a copy of res with BudgetBaselinesBehind cleared, so that BudgetStop and BudgetAdvice (verifytree/verify.go:195-196, 210-213) give the cut-tests or baseline-raise way forward. Keep the merge advice on the refused-merge path, since a merge is still the way forward there. Unverified: whether verifyFailureFindings reads BudgetBaselinesBehind through any call other than BudgetStop and BudgetAdvice (verifygate.go:443-448)."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/verifygate.go:207
    summary: A merge that fails with an error, such as a fetch of an unreachable origin, turns what was a terminal budget halt into a gate error, where the record asks to halt as today when the merge does not succeed
    fix: "In mergeParentForBaselines, stop returning the merge's error as the gate's error. Log it at Warn and return merged false with a note that names the error, for example \"The gate tried to merge the parent branch, which holds the landings that set those cost baselines, and the merge failed: <err>.\", so the gate fails terminally with today's budget findings. Unverified: whether a parentlock cancellation can reach here as an error while the context is context.Background; if one can, keep returning that one."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/landingshed/parentmerge.go:211
    summary: The shared tail's dirty-tree comment says a commit would make the head hold work of its own, which is false for MergeParentIntoWork, whose head holds work
    fix: "Reword the comment above the dirty-tree refusal in mergeTipIn so it holds for both callers, for example: \"The merge guard refuses uncommitted changes, and a commit made here would mix them into the merge, so the way forward is removal.\" Keep the refusal text, which still fits both callers."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedrecipe/recipe.go:266
    summary: Env.Landing's doc says no field of it is read here and that it is the landing rows' passthrough, but the verify gate entry now reads Landing.ParentBranch and hands the struct to a non-landing gate
    fix: "Rewrite the Env.Landing doc comment in internal/shedrecipe/recipe.go:266-269. Say that it is the landing deps the caller fills as a unit. Say that each landing row's entry hands a copy to its landingshed constructor, and that the verify gate entry reads ParentBranch and hands a copy to its parent merge. Drop \"no field of it is read here\"."
---

## Findings

### [BLOCKING] Only one family of the run's verify steps merges the parent

**Location:** `internal/shedrecipe/entries_gate.go:314`

**Issue:** The amended entry asks the run to merge the parent and verify again "when a verify step of its own ends budget-only with `BudgetBaselinesBehind` set".
The diff wires the merge only into `loomshed.NewVerifyGate` through shedrecipe's verify gate entry.
These sites still halt on such a result with no merge attempt:

- the webster implementer gate (`internal/websterengine/verifygate.go:533-536`, `:607`, `:650`);
- the weaver plan-level verify (`internal/weaverengine/verify.go:227-228`, `strand.go:194-195`);
- the guard pass (`entries_gatefixer.go:191`, built with nil).

The change description's design decision declines the webster sites, but it is the writer's own claim and no ruling or `Added after Discussion` entry backs it.
It does not mention the weaver sites.
The PR-Review and Finalize gates in `internal/landingshed` may already run after a parent merge-in; that is unverified.

### [BLOCKING] The new test stands in for landingshed's merge

**Location:** `internal/loomshed/verifygate_integration_test.go:128`

**Issue:** The subtest's `mergeParent` closure hand-writes the `ParentMerge` seam: it scripts a `git merge` and supplies a made-up refusal, "the parent lock wait was paused".
In production only `landingshed.MergeParentIntoWork` fills that seam (`entries_gate.go:315-319`).
`PATTERN-test-stand-ins` says that when another module fills the seam in production, the fake simulates that module.
So this is a stand-in, which the constraints make BLOCKING.
As a result no test runs `MergeParentIntoWork`'s status commit, dirty refusal, conflict handling or paused-lock mapping, or the shedrecipe wiring.

### [MEDIUM] Paused parent lock wait: false "pause is now cleared", resume re-halts

**Location:** `internal/landingshed/parentmerge.go:175`

**Issue:** `MergeParentIntoWork` returns the guard's ErrPaused reason with a nil error.
The gate then fails terminally, and nothing sets `ClearPauseAfter`, which `persistHalt` needs before it clears `pause_after` (`shedengine/run.go:432-436`).
`PauseRequested` reads `pause_after == CurrentProducer` (`loomcli/landingparentlock.go:59-64`).
So a resume while another run still holds the lock reads paused again and halts at once.
The halt's own text promises the opposite: that the pause is cleared and the resume waits in the queue.

### [MEDIUM] Stale merge advice after the gate merged

**Location:** `internal/loomshed/verifygate.go:268`

**Issue:** On the unchanged-tree path and on the second arrival, the gate's note says it merged the parent's tip.
The `verifyFailureFindings` text after the note still ends with `BudgetAdvice`: "send the run back to merge its parent branch, which holds the landings that set the cost baselines of …, then resume it" (`verifytree/verify.go:211-213`).
The halt's way forward is a step the gate has just taken.

### [LOW] A merge error is a gate error, not today's halt

**Location:** `internal/loomshed/verifygate.go:207`

**Issue:** Before the change, a budget-only result behind its baselines ended in a terminal halt with its way forward.
Now an operational failure of the merge, such as `ReadParentTips(true)` failing to fetch (`parentmerge.go:80-82`), is returned as the gate's error.
The record asks to "Halt as today … when the merge does not succeed".

### [LOW] Dirty-tree comment false for the new caller

**Location:** `internal/landingshed/parentmerge.go:211`

**Issue:** The comment "A commit would make the head hold work of its own, which is refused" sits in `mergeTipIn`, which `MergeParentIntoWork` now shares.
For that caller the head holds work of its own by definition.

### [LOW] Env.Landing doc stale

**Location:** `internal/shedrecipe/recipe.go:266`

**Issue:** The doc says "no field of it is read here" and calls it the landing rows' passthrough.
`entries_gate.go:315` now reads `env.Landing.ParentBranch` and hands the struct to the verify gate.

## Rejected

- No merge record after a partial merge (code-correctness F3). When `TaskHead` or `WriteMergeRecord` fails after `Resolve`, the merge record is not written. That tail is `MergeParent`'s unchanged code, the failure is a rare write error, and `BranchPoint` already treats a lost record as tolerated, falling back to the merge base. The diff adds no new way to lose data.
- Double `attempt` count and `clock.arrive` on the second arrival. The code-correctness lens ran this case and found it changes only the attempt label; the budget clock's start is kept.
- `context.Background()` in `mergeParentForBaselines`. It matches the `verifytree.Verify(context.Background(), …)` call the gate already makes, so it adds no cancellation gap the gate did not have.

## Focus departures

- On the effects of a parent merge made inside a gate arrival, the directive asks about "the conflict-resolution session started while the gate's caller session is live". I did not settle whether a conflict session that `mergeresolve` starts under the row's name can run beside the row's own live writer or fixer session; I read `mergeresolve/spec.go` but not shuttle's per-row session rules. The other points of that entry are settled. The gate's dirty check runs before the merge, `mergeBase` is read live on the second arrival, the merge record is written, and a stuck conflict aborts through `abortAndStuck`. Pause holds are F3.
- On the coverage of verify sites, the directive asks whether the landingshed sites can halt without a merge attempt. I did not settle whether a parent merge-in runs before the PR-Review and Finalize gates, so F1 asks the fixer to check that before wiring those sites.
