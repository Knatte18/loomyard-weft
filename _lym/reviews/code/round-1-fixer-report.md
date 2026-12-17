---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed texts, then added that a note whose profile is not light or solid is also escalated to the orch, since `waits` alone gave a research or docs note no route to a task. The `motif-from-note` settlement row is reworded to match."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "A run's agent is told to leave the entry as it stands rather than to leave it a note, since the refused write is mostly an edit of an existing task. The reason refusal's way forward now says to drop motif_reason from the write, which also fits a clear."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Code review round 1, fixer report

## Changes

- F1: the triage agent's darn and motif write texts take the recipe and profile from `lym board entry-types`.
- F3: a filed recurring task carries `motif_reason`, which is now a guarded recurring field.
  A recurring bug or enhancement note on motif with no reason is refused with a way forward that names the note.
- F4: the triage create write refuses a motif task with no reason when any of its notes is a bug or enhancement.
- F5, F9: a run's agent cannot set, change or clear a reason, and both its refusals give steps it may take.
- F6: the three start refusals say a bug or enhancement entry also needs `motif_reason`.
- F7: the shared triage section gives no write; the promote and merge steps sit in the orch section.
- F8: the intake agent's new note may carry no `motif_reason`.
- F10: `lym board entry-types` is on the read-only allowlist.
- F11: the overview and `internal/dobbyengine/doc.go` point at the rule set.
- F12, F13, F14: the board skill and profiles help, the PATTERN background and the `scopeChanged` comment.

Each red check broke the covered line, ran the test through the gate, and restored the line:

- `TestFileRecurringFilesOneReleasedTaskPerPeriod/Daily_MotifBugNoteWithAReason`: the filing was refused for a missing reason.
- `TestTriageStrandGuard`, the relabelled and folded bug note rows: the writes passed.
- `TestTriageStrandGuard/MotifTaskOfAListedNoteOfAnotherType`: refused with motif dropped from `triageRecipes`,
  which settles the fact the review left unverified.
- `TestMotifReasonGuard`: the clearing write passed, and the run agent's refusal lacked its way forward.
- `TestIntakeStrandGuard/NewNoteWithAMotifReason`: the write passed.
- `TestRaddleStartRefusal`, `TestReadStoredRecordStartRefusal`, `TestNoStoredRecordStartRefusal`: the refusal text differed.
- `TestRows_PatternsDenyAndAllow/read-only-lym_board_entry_types` (tier 1): the command was denied.
- `TestRecurRuleRefusesWrites/FileAMotifBugNoteWithNoReason`: the refusal named the unfiled task's slug.

The first fixes were gated once, together, before their per-group commits; the self-check fixes likewise.

## Self-check

- fix-code-consistency, LOW, package doc's recurring field list omits `motif_reason`: fixed.
- fix-code-consistency, LOW, `doc.go` and `task.go` omit clearing: fixed.
- fix-code-consistency, LOW, `motif-from-note` row still reads "needs a Discussion": fixed.
- fix-code-correctness, LOW, a recurring note with no reason is told to upsert an unfiled slug: fixed.
- fix-proposal, MEDIUM, a run agent editing a task is told to leave it a note: fixed (under F5).
- fix-proposal, LOW, the way forward does not fit a clear: fixed (under F5).
- fix-proposal, LOW, a note needing another profile has no route to a task: fixed-differently, escalated to the orch;
  the board still admits only light and solid from the triage agent.
- fix-proposal, LOW, the dobby package doc says the prompt names no profiles: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
