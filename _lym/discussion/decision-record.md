## Goal

```markdown
Seen in the Code-Review of dobby-pause-lift-resume (finding F4, round 1):
the dobby counts any stop a run made while a `lym tender pause` covered it as that pause's hand-back.
That includes an awaiting hand-off, or a block or failure the pause did not cause.
When the pause lifts, the dobby resumes such a run silently through batten's run-status check.

Idea: narrow the hand-back.
In `nextPauseEpisode`, skip stops whose state is awaiting (`shedengine.StateAwaiting`),
and count a failed or blocked stop only when batten raised it as a pause refusal.
Batten marks that refusal with a named kind on the run status, never by matching message text;
the status carries no such kind today.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dobbyruns-refusal-read-untested (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-understated (class consistency, severity MEDIUM, open in rounds 1)
  - parked-driver-pause-refusal-no-kind (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
