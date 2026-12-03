---
verdict: APPROVED
findings:
  - id: F1
    carries: F5
    severity: MEDIUM
    class: design
    location: contracts/orchrole/role-autonomy.md:182
    summary: "A bug note the dobby's triage holds, such as one filed before full autonomy was set, is still never released: Triage of bug notes only takes notes a line lists, the dobby never lists a held note (internal/dobbyengine/triage.go:187), and Releasing every other note sends every bug note back to triage, so the amended entry's every note it can build is not met and the text does not say these notes wait."
    fix: "In contracts/orchrole/role-autonomy.md, Releasing every other note, replace line 182 (\"Bug notes stay with Triage of bug notes, which batches them as the dobby lists them.\") with two sentences: \"A bug note stays with Triage of bug notes while it is younger than the prime's `beam.triage_wait_h` hours, read with `lym config beam --resolved` in the prime worktree. One still a note past that age is one the triage holds or passed over, since the dobby lists every bug note it does not hold as due by then: take it here like any other note.\" Then change line 180 from \"every note not labelled `bug` that you can build on your own\" to \"every note you can build on its own that this section takes\", so the bug notes past that age are among them. The age bound rests on postTriage listing a non-held bug note as due once now minus its creation reaches the wait (internal/dobbyengine/triage.go:194) and the triage section making a task of a group holding a due note (role-autonomy.md:162-163); a note skipped there for outsider text or a fix wider than darn is skipped here too by this section's own bullets. In _lym/landing/summary.md, rewrite the Design decisions bullet \"Bug notes stay with the triage section and its batching\" to say a bug note past the triage wait that is still a note is taken by the new section, so a held note is released too."
prior:
  - id: F1
    status: resolved
    answer: "Line 184-185 reads the board at the start of every turn while `lym config beam --resolved` reads full, whatever woke the orch, which covers a beam's orch (it checks its own worktree's value) and one switched to full by the toggle, from its next turn. The summary now claims only that, and says no dobby line lists non-bug notes."
  - id: F2
    status: resolved
    answer: "Line 210-214 chains each running or released task sharing a module label and each task the pass releases ahead of it, never a task the pass leaves unreleased, and drops a task that already waits on it; the draft-task bullet (216-217) and triage (168) use the same rule. The fixer's reason against chaining onto an unreleased project member holds: projectrelease.go releases a project's drafts only through the project."
  - id: F3
    status: resolved
    answer: "Line 218-224 is one rule. It matches internal/boardengine/projectrelease.go: a null status on a project with empty status releases its draft members in one write (lines 43-54), a done or run-status project is refused with the per-member way forward (40-42), and a member's own set-status bypasses its project (36-37), which the done-project and bundled-fixes exceptions use. Triage refers to it at line 170."
  - id: F4
    status: resolved
    answer: "role-autonomy.md:196-198 leaves a bench, spike or other exploration without an exact run cap, in the policy's words, and board-policy.md:71-72 says the orch releases one that states the cap. Studies with nothing to run take profile research without a cap in both files, so the two agree."
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "Line 192-195 builds a note waiting on another entry with that entry in depends_on, except when the wait leads, directly or through further depends_on, to an entry waiting outside lym; the draft-task case is covered in the same bullet."
  - id: F7
    status: resolved
    answer: "orch-role.md:386 now says a code-fix note is released as the run loop and role-autonomy.md say; the run loop releases on approval and Working rules (orch-role.md:507) name role-autonomy.md as the exception, so the two files agree."
---

### [MEDIUM] Bug notes the triage holds are still never released under full

**Location:** `contracts/orchrole/role-autonomy.md:182`

**Issue:** The parent ruled F5 in scope, and the code still does not do it.
Line 182 sends every bug note to Triage of bug notes.
That section acts only on notes a `[dobby triage]` line lists (line 174-175: "never take a note the line does not list").
The dobby never lists a note in its held set (`internal/dobbyengine/triage.go:187`).
Its held set takes every bug note at the first triage and each one filed while the prime or the note's chain stood below full (`advanceTriage`, triage.go:156-166).
An enhancement note filed before full is released on the orch's next turn, while a bug note filed at the same moment stays a note indefinitely.
The amended entry asks the orch to release every note it can build, so this is a gap in the scope, and the text does not tell the orch, or the operator reading the change description, that such notes stay waiting.
The proposed fix uses the board-visible age of a note against `beam.triage_wait_h`.
After that wait a bug note the dobby does not hold has been listed as due and bundled, so one still a note past it is held or was passed over.
The fix needs no new dobby state, which the orch cannot read: no CLI prints `TriageState.Held`.

## Rejected

- **A note's own `beam.autonomy` chain.**
  Releasing every other note gates on the orch's own resolved value (line 184-185), while the triage lists only bug notes whose board chain resolves to full (`NoteView.bugNote`, triage.go:46-48).
  So an enhancement note in a project whose `run_settings` set `beam.autonomy` lower is released, while a bug note in the same project is not.
  This is not raised:
  role-autonomy.md's Whose value applies says steps taken for the orch's own worktree read its own value, a release is such a step, and the per-task key's template text governs how the orch settles a task's halts.
  The inconsistency is no BLOCKING defect, and an incremental round raises nothing lower.
- **Raddle-filed drafts.**
  The fixer's self-check deferred raddle's texts (`internal/loomengine/raddletable.go`, `internal/loomshed/raddlefile.go`), which still say the operator releases a split's drafts.
  The amended entry asks the orch to release every draft task, so releasing them is in scope.
  The stale wording sits in files this range does not change and is no BLOCKING defect.
- **A rename note.**
  board-policy.md:63-65 runs a rename alone, depending on every task released before it, while the new `depends_on` rule chains only tasks that share a module label.
  A rename released under full can run beside other tasks and conflict at landing, which Parent-Align handles.
  That is no BLOCKING defect, so it is not raised in this incremental round.
- **Project release from a draft project status.**
  Projects never read draft: `applyDraftRule` drafts only entries of kind task (internal/boardengine/draft.go:22-25).
  So the single `set-status` write line 222 names releases the members, as `setStatusReleasingProject` does for an empty-status project.
