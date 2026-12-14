## Goal

```markdown
Imported from [issue #456](https://github.com/Knatte18/loomyard/issues/456).

**What happened.** "The research follow-up note's prescribed slug, the task slug with `-decisions`, is 35 characters and the board refuses slugs over 32", so the agent filed the note under a slug of its own choosing.

**Why it is abnormal.** lym's instructions prescribe a slug that lym's board refuses whenever the task slug is long, and whatever looks the note up by the prescribed slug will not find it.

**What to do.** Make the prescribed follow-up slug fit the limit (shorten the suffix or define a truncation), or cap task slugs so the suffixed form always fits.

Provenance: farm-tier2-after-throttle/Darn-Write.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - followup-note-slug-cut-clash (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
