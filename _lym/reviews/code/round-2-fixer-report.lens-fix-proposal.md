```yaml
lens: fix-proposal
outcome: reported
```

Fix-proposal lens: F1 was the only finding fixed as proposed. I found one issue.

**[MEDIUM] Bug notes the triage deliberately leaves as notes are released after the wait**
- Changed text: `contracts/orchrole/role-autonomy.md`, Releasing every other note (lines 179-185). Line 180 now reads "every note you can build on its own that this section takes", and the added sentence says to "take it here like any other note".
- Summary: the proposal routes every bug note still a note past `beam.triage_wait_h` into this section. That includes a bug note the triage skipped on purpose because its fix is wider than darn.
- Evidence:
  - Triage of bug notes (line 173) says "A note whose fix needs more than darn `light` or `solid`, such as a feature, a scope change or a wide change, stays a note."
  - Release section line 207-209 gives a wide change profile `solid`, and its only wide-change guard is line 199-200, which covers a note needing a Discussion or splitting into several tasks.
  - So a wide-fix bug note skipped by triage becomes a `solid` darn task once it is past the wait. That reverses the triage rule.
  - The reviewer's fix claims a note skipped there for "a fix wider than darn is skipped here too by this section's own bullets". Line 199-200 does not state that.
- Suggested change: add to the line 182-185 text that a bug note whose fix needs more than darn `light` or `solid` stays a note here too, as in the triage section.

No other case held. The age bound is readable from the board, since `created` is a board entry date (`internal/boardengine/doc.go:140`). The bug note in the same turn as a due line does not double-bundle, because a merged or promoted note is no longer a note.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `created` in `internal/boardengine/*.go`, to check the board exposes a note's age; my context lacked it.
