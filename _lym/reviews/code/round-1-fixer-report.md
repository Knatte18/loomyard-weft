---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposal to set FiledByRun only for a filer in a run status was not made. A landed task holds the done status, not a run status, so its notes would lose the line at once when the run ends. FiledByRun is set for a filer slug that names a task whose run reads or holds no run status, and stays false for a non-task slug or an unread run."
  - id: F8
    disposition: fixed-differently
    reason: "Neither proposed state or mark was added. The intake strand cannot file a note with a project (internal/boardengine/intakeguard.go, judgeIntakeAdd), so an intake note reaches a beam only when another actor moves it mid-intake. Only the prime's dobby, which runs the intake and owes the line at its conclusion, now holds intake notes; a moved note follows its cadence under the beam."
  - id: F9
    disposition: fixed
---

## Changes

- F1: flag-only reinterpretations `beam-triage-filer-wait` (hub, worktree and local `beam.yaml`, open notes' and plain projects' `run_settings`) and `profiles-triage-filer-wait` (run profile blocks, which the finding did not name).
  The flaggers that shared their shape with the batch-cap ones were extracted.
  The configreg registration tests list the new IDs.
  `TestFlagTriageFilerWait` is new; with `setsImmediate` always false it failed with `flagged = []; want 4 lines`.
- F3: empty commit with a `Root-Cause:` trailer, and a section in `_lym/landing/summary.md`.
  The reported note is `fabric-pull-spins-after-rev-list`.
  Its board history holds `outsider_text: true` from the commit that added it at 08:57:53Z until it became a task at 09:37Z, and triage never covers such a note.
  That rule is intended, so no code changed for it.
- F4: a failed read of the intake record is logged once per episode and triage goes on.
  `AnUnreadableIntakeRecordStillListsNotes` is new; with the early return restored it failed with `decode failed`.
- F5: `contracts/orchrole/role-triage.md` describes the filer wait.
- F6: `**Door:** one-way`; `lym loom validate-description` passes.
- F7: see the disposition.
  `TestHubIntakeDeps_ReadsTheBoard` has a done task's note and a beam agent's note; with `FiledByRun` taken from any `filed_by` it failed.
- F8: see the disposition; the package doc and `docs/overview.md` say which dobby holds intake notes.
  No test was added for a beam dobby.
- F9: the `BatchMin` field doc and `README.md`.

## Self-check

- fix-code-correctness, LOW (the way forward can lengthen the wait): fixed differently; the lines now say to cap the wait at 30 minutes where it is longer.
- fix-code-consistency, LOW (summary `## Tests` misses the new coverage): fixed.
- fix-code-consistency, LOW (`docs/overview.md` omits that only the prime's dobby holds intake notes): fixed.
- fix-proposal, LOW (the way forward can lengthen the wait): same as the first, merged.

## Disputed

None.

## Deferred

None.

## Rulings

None.
