## Goal

```markdown
## Seen (2026-11-28, `kde-window-placement-build`)

At a Webster run exit, the audit raised `parent-write` against `_lym/loom/friction/webster-master.md`, changed since Master spawned.
That file is Master's own friction note: `_lym/webster/state.json` lists it under `masterNotePaths`, and the finding's own text says Master may write its friction note.
The way forward it named, restoring the file to the records commit, deletes the note, since that commit does not hold it; `lym webster accept-audit` refuses while the file differs.
So the run lost its friction note to clear a false finding.

## Idea

The parent-write audit admits every path in `masterNotePaths`, so a Master friction note never raises a finding.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-28): Admit-all part is overtaken; fix the friction way forward

Decision: The entry's Idea is already on main (20d3c9ee1); the kde-window-placement-build finding was the mixed-binary case. Make only this change: the parent-write audit's way forward for a path under the friction directory must not tell the master to delete the note (no rm); name keeping the note and restoring only non-friction paths. Add or adjust the test row that pins that wording.

Rationale: The finding came from an old binary; the remaining real defect is a way forward that deletes a friction note. Settled by the orch under autonomy.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - deleted-friction-note-accepted-as-kept (class design, severity MEDIUM, open in rounds 1)
  - friction-mixed-and-no-base-cases-untested (class design, severity MEDIUM, open in rounds 1)
  - missing-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
