---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/landingparentlock.go#parentLockDeps
    summary: The pause seam clears pause_after in its own status write before the halting Stuck is persisted, so a cancelled ctx, a failed halt persist or a step that dies in between loses the operator's pause with no record and the next resume runs past the row.
    fix: "Make the clear part of the write that records the halt. In internal/loomcli/landingparentlock.go, have ConsumePause only report (the read plus loomcore.PauseRequested, no UpdateJSON). Add a bool field to shedengine.OutputPointer (for example ClearPauseAfter) documented as clearing pause_after and pause_after_by in the blocked persist of a halting Stuck. In internal/landingshed/parentguard.go ensure, return the ErrPaused case so its caller sets that field on the halt ending (internal/landingshed/stuck.go halt, called from finalize.go landUnderLock and parentmerge.go). In internal/shedengine/run.go, where output.Halt persists StateBlocked (around line 444), clear PauseAfter and PauseAfterBy in that same UpdateJSON when the field is set; persistMarked has no parameter for clearing pause_after alone, so one must be added. Update TestParentLockDeps_PauseAfterTheWaitingRowEndsTheWaitOnce and TestGuardedRows_PausedLockWaitHalts to assert the clear on the blocked status instead of in the seam. Unverified: how the parent-merge rows' callers turn the guard's reason into a halt, beyond the parentmerge.go return read; and that the moved assertions still fail once the clear is removed."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:99
    summary: The status contract still says pause_after stays recorded across a halting outcome, that a fired condition pauses the run and clears both keys, and that pause_after is cleared with pause_before; the lock-wait firing now halts blocked and clears pause_after and pause_after_by alone.
    fix: "In contracts/specs/loom-status-spec.md, in the pause_before / pause_after section after the line that says pause_after stays recorded across a halting outcome or a producer error, add that a pause_after naming the row waiting for the parent lock ends that wait mid-row, halts the run blocked at the row, and clears pause_after and pause_after_by while pause_before stands. Amend the pause_after row of the key table (line 67) and the closing labels paragraph (line 112) to name that case. If F1 moves the clear into the blocked persist, word it as cleared in the write that records the halt."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedengine/status.go:205
    summary: The Status field-ownership comment says Shed clears PauseBefore and PauseAfter together, only in the persist recording StatePaused for a fired condition and in Goto; pause_after and its label are now also cleared alone at the parent lock wait's halt.
    fix: "In the Status doc comment in internal/shedengine/status.go, after the line saying Shed clears PauseBefore and PauseAfter together, add a line stating that PauseAfter and PauseAfterBy are also cleared alone when a landing row's parent lock wait halts on a pause_after naming that row. Keep it self-contained: name the event, not the loomcli function. If F1 moves the clear into Shed's blocked persist, say Shed clears them in that persist."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym is a changed tier0 test the latest passing verify call did not run, and the change description names nothing it did not run.
    fix: "In _lym/landing/summary.md, before the ## Merge danger section, add an account of what was not run that names TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet and the call that runs it: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/parentguard.go:113
    summary: A pause that ends a lock-queue stretch, where the lock is free but another run's turn comes first, has an empty holderSlug, so the new way forward reads 'until  frees the lock' and names no one.
    fix: "In parentGuard.ensure's parentlock.ErrPaused case in internal/landingshed/parentguard.go, when holderSlug is empty, word the note for a queue wait, for example 'halted while waiting in the parent lock queue on %q behind other runs, as \"lym loom pause --after %s\" asked, and that pause is now cleared; way forward: run \"lym loom resume\", which waits in the queue again until its turn comes', and keep the present text when holderSlug is set. Add a row for the empty-holder case to TestParentGuard_EnsureReasonsAndErrors only if a fixture there can make a queue stretch end in a pause; unverified, since the fixtures read show only a held lock."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The second Design decisions bullet says clearing at the fire matches how the engine treats a fired --before or --after, but the engine clears all four condition keys and records paused, while this path clears only pause_after and its label and leaves the run blocked.
    fix: "In _lym/landing/summary.md, rewrite the second Design decisions bullet's first sentence to say the clear follows the engine's rule that a condition is spent once it fires, and that unlike the engine's fired condition it clears only pause_after and its label and leaves the run blocked at the row rather than paused."
---

### [MEDIUM] The pause is cleared before the halt that spends it is recorded

**Location:** `internal/loomcli/landingparentlock.go#parentLockDeps`

**Issue:** `ConsumePause` writes the status file to clear `pause_after` and `pause_after_by` when it reports true, and only afterwards does `parentGuard.ensure` return the reason that `halt` turns into a halting Stuck which Shed persists as blocked.
`halt` returns the cancellation error instead of a Stuck when ctx is cancelled (`internal/landingshed/stuck.go:45-51`).
A failed blocked persist, or a step that dies between the two writes, leaves the same state.
In each case the row stands with no `pause_after`, so the next resume or relaunch waits in the queue and runs past the row without the stop the operator asked for, and nothing records that the pause fired.
At the review base the pause stood on every such path.

### [MEDIUM] The status contract misdescribes pause_after after this change

**Location:** `contracts/specs/loom-status-spec.md:99`

**Issue:** The spec says `pause_after` "stays recorded across a halting outcome or a producer error", that "A fired condition pauses the run and clears both keys", and in its key table that it is "cleared with pause_before".
The lock-wait firing now halts the run blocked and clears `pause_after` and `pause_after_by` alone (`internal/loomcli/landingparentlock.go:76-77`), so the contract is false for that case.

### [MEDIUM] The Status field-ownership comment no longer holds

**Location:** `internal/shedengine/status.go:205`

**Issue:** The comment names Shed's fired-condition persist and Goto's persist as the only writes that clear `PauseBefore` and `PauseAfter`, always together.
The parent lock wait's seam now clears `PauseAfter` and `PauseAfterBy` alone, from outside Shed.

### [MEDIUM] The change description omits a changed test left unrun

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric's `## Changed tests left unrun` names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry the diff lowers, as unrun by the latest passing verify call.
The change description has no account of what was not run.

### [LOW] An empty holder slug in the new way forward

**Location:** `internal/landingshed/parentguard.go:113`

**Issue:** `holderSlug` is set from `holder.Owner.Slug` in `OnWait`; a lock-queue stretch carries the zero record (`lockWaitKind`, `parentguard.go:127-130`).
A pause during such a stretch renders `held by , ...` and `until  frees the lock`.
The first half predates the diff; the diff adds the second use, in the way forward itself.

### [LOW] The change description overstates the match with a fired condition

**Location:** `_lym/landing/summary.md`

**Issue:** The engine's fired-condition persist clears `pause_before`, `pause_after` and both labels and records `paused` (`internal/shedengine/persist.go:162-167`, `run.go:261-266`).
The new path clears only `pause_after` and its label and leaves the run blocked, so "matches" names a difference as a match.

## Rejected

- Focus 2 (clearing `pause --after` mid-wait so a resume runs past the row): the goal licenses clearing the pause, and the fired pause has already stopped the run at the row; not a defect beyond F6's wording.
- Focus 3 (resume from the blocked halt): Shed does not short-circuit `StateBlocked` (`internal/shedengine/run.go:232`), so `lym loom resume` re-runs the row at Publish, Finalize and the parent-merge rows, which all call `ensure`; a holder change is handled by the wait itself. Only the empty-slug wording (F5) is wrong.
- Focus 4, `sheddriver` relaunch admission: `AdmitRelaunch` compares against the conditions recorded at spawn, and the halt's tackler or arbiter spawns after the clear, so it still holds.
- Focus 5: no command help, package doc, doc under `docs/` or stencil still says the fired pause stays recorded or needs a goto, beyond F2 and F3; no other pause-ended wait was found.
- Focus 6: the moved functions are verbatim apart from the `ConsumePause` body and one doc line; `landingdeps.go` counts 1061 lines, matching the lowered ratchet entry, and the new file's header and the commit messages describe what each does.
- Merge danger: `two-way` holds, since the diff changes no record format and pushes nothing, and `landing` covers what it can break.
