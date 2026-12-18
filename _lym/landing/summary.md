# Shorten PATTERN.md entries to leave room under its headroom line

`PATTERN.md` had grown past the headroom line `internal/patternlint` enforces (95% of the 16 KiB cap, 15,564 bytes).
At 15,636 bytes, any design that declared a new entry failed the headroom lint and had to stop to work out which other entries to shorten.

This change shortens the overview's long entries to 13,334 bytes, 2,230 bytes under the line.
Each entry keeps its trigger and its core rule.
The overview drops secondary clauses, such as caller lists, file names and test notes, and only where the entry's background file under `pattern/` already states them.
That keeps every rule's full statement in the repository.
No rule is added, changed or removed, and no entry ID, `(test)` marker or background link changes.

The discussion spec (`contracts/specs/loom-discussion-spec.md`) and the designer's PATTERN directive (`contracts/stencils/pattern/pattern-directive-designer.md`) now ask for one more thing.
A design whose added or changed entries would take `PATTERN.md` past the headroom line also lists the entries it shortens, as `changes` bullets in `## PATTERN changes`.
The design then settles where the room comes from, before any code is written.

## Design decisions

- The overview line is a pointer, and the background file holds the full rule.
  A clause left the overview only where a background already states it.
  The checked cases include the pull request callers in `PATTERN-github-auth`, the per-file split in `PATTERN-fabric-boundary`, and the forced-command, masking and subuid limits in `PATTERN-gate-farm`.
  Clauses that no background states stay in the overview.
  Examples are the hub-reachable workspace files in `PATTERN-cwd-resolution`, the milestone or max-age push trigger in `PATTERN-pair-remote`, and `lymnet`'s counterparts in `PATTERN-test-isolation`.
- No background file was edited.
  Several backgrounds open with the old long overview wording, which now reads as their fuller statement.
- The headroom line and the lint are unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** pattern
