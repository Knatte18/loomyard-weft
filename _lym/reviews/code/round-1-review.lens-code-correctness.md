```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with a concrete input.

**Functions and branches, the case run, and the verdict**

- `NewVerifyGate`, the merge branch (`internal/loomshed/verifygate.go:263-276`). Each case is correct:
  - **Told no merge:** with `mergeParent` nil, or `mayMerge` false on the second arrival, it falls through to the old terminal return.
  - **Not behind:** a budget-only result with `BudgetBaselinesBehind == ""` falls through.
  - **Not budget-only:** a result with other failures standing falls through.
- **Second arrival** (`arrive(false)`, `verifygate.go:271-275`). Each case is correct:
  - A pass returns the plain pass with no note.
  - An error returns the error without the note.
  - A non-budget failure, such as a test failure on the merged tree, comes back non-terminal with the merge note prepended, so a fixer gets it.
  - A budget-only failure comes back terminal with the note prepended.
  - A dirty, headroom, notebook or comment-lint failure comes back non-terminal with the note.
  - In the darn form, `failedBefore` is set by the second arrival's own run.
  - `attempt` advances twice and the budget clock's `arrive` is called twice. That only updates the attempt label, and the clock's start is kept.
- `mergeParentForBaselines` (`verifygate.go:291-314`). Each case is correct:
  - A failed `HeadTree` read returns an error.
  - An error from the merge is wrapped and returned.
  - A refusal comes back terminal with the reason.
  - An already-up-to-date merge leaves the tree as it was, so the gate halts on the "left the tree as it was" note.
  - A merge that moves the tree reports merged.
- `MergeParentIntoWork` with an ordinary refusal or lock-record reason (`parentmerge.go:173-182`): correct. The reason is returned with no error.
- `MergeParentIntoWork` with `parentlock.ErrPaused` (`parentmerge.go:175-177`): **wrong**. See F1.
- `commitStatusAndPickTip` with `CommitStatus` nil, or with `CommitStatus` erroring (`parentmerge.go:186-193`): correct, and the same as before the refactor.
- `MergeParent` after the refactor: correct, and the same order as before.
- `mergeTipIn`:
  - A `Resolve` Stuck aborts the merge and returns the reason: correct.
  - An error after the merge commit, from the `TaskHead` read or from `WriteMergeRecord`: **state left inconsistent**. See F3.
  - The dirty-tree refusal: **wrong way forward in this context**. See F4.
- The `shedrecipe` wiring with `ParentBranch == ""` passes a nil merge, and with `ParentBranch` set it passes the row name as the producer: correct.
- A merge error, such as an origin that cannot be fetched: **changes the outcome**. See F2.

**Findings**

**F1 — MEDIUM, design.** `internal/landingshed/parentmerge.go:175-177`.
When a pause ends the parent-lock wait inside the gate, the pause stays pending, but the halt says it was cleared, and a resume can halt again at once.
- `MergeParentIntoWork` drops `parentlock.ErrPaused` and returns the reason alone, so the gate halts terminally through shuttle. The halt never sets `ClearPauseAfter`.
- Compare the other callers, which spend the pause: `internal/loomshed/dependencyawait.go:195-199` and `internal/landingshed/stuck.go:79-81`.
- `persistHalt` clears `pause_after` only when told to (`internal/shedengine/persist.go:103,125`).
- `PauseRequested` reads `pause_after == CurrentProducer` (`internal/loomcli/landingparentlock.go:59-64`). On resume, while another run still holds the lock, the wait reads paused again and halts at once.
- The reason text the halt shows says "that pause is now cleared; way forward: run \"lym loom resume\", which waits in the queue again" (`internal/landingshed/parentguard.go:117-119`). Both claims are false on this path.

**F2 — LOW, design.** `internal/loomshed/verifygate.go:299-302`.
A failed merge is now a gate error (`shuttle: gate: …`, `internal/shuttleengine/wait.go:629-630`). Before the change, this case was a terminal budget halt that named the merge as its way forward.
- One such failure is an origin that cannot be fetched: `ReadParentTips(true)` errors at `parentmerge.go:80-82`.
- The decision record asks to "Halt as today … when the merge does not succeed". An operational merge failure now ends the run as an error instead of that halt.

**F3 — LOW, design.** `internal/landingshed/parentmerge.go:225-242`.
The `TaskHead` read or `WriteMergeRecord` can fail after `Resolve` has already committed the merge.
- HEAD then holds the merge but no merge record, and the gate returns an error.
- `BranchPoint` falls back to the merge base with the local parent, which can lag (`parentmerge.go:362-371`).
- A re-step finds the tree already merged: it either passes or ends on "left the tree as it was". Neither path writes the record again.

**F4 — LOW, design.** `internal/landingshed/parentmerge.go:210-213`.
The dirty-tree refusal and its comment were written for a branch holding no work of its own. Through `MergeParentIntoWork` they reach a branch that holds work.
- The comment, "A commit would make the head hold work of its own, which is refused", is false here.
- The way forward, which says to remove the changes and keep them elsewhere, is too narrow: committing them is valid for a work branch. Compare `dirtyWayForward` at `internal/landingshed/verifygate.go:266`.

No throwaway repositories created.

**Tool calls**
- Read the budget clock's `arrive`, `arm` and `failed` (`internal/loomshed/verifybudget.go`): to check the double attempt count, which the manifest lacked.
- Grepped `persistHalt` and its pause handling (`internal/shedengine/persist.go`): to confirm a halt keeps `pause_after` unless told to clear it, which the manifest lacked.
- Grepped how shuttle handles a gate error (`internal/shuttleengine/wait.go`): to learn what a merge error becomes, which the manifest lacked.
