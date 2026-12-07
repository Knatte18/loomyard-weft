## Goal

```markdown
## What was seen (2026-12-07)

Run `area-outside-needs-survey` passed its 60-minute Darn-Write bound while its writer waited on a live tier3 gate test, a long walk its task asks for.
The dobby chased it as an overrun and sent a piecer.
The piecer nudged the busy agent over creel and then read the creel journal for a reply,
a lookup lym can make without an agent, and escalated with "wait" as its recommendation.
The operator found it odd that an agent was spent on this (operator, 2026-12-07).

## Idea

- The overrun chase counts a live gate process owned by the run, or an agent mid-turn, as progress, and sends no piecer while it lasts.
- Where a nudge's reply decides the next step, lym reads the reply itself instead of an agent reading the journal.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): Idea 2 leaves this fix

Decision: Drop idea 2 (lym reads a nudge's reply itself) from this bug fix; the orch files it as a board note. Idea 1 alone settles the reported case.

Rationale: Idea 2 is a separate feature with its own design, and with idea 1 the case no longer sends a piecer.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - at-work-takes-whole-of-waitlive (class scope, severity MEDIUM, open in rounds 1)
  - background-busy-counts-as-mid-turn (class design, severity MEDIUM, open in rounds 1)
  - no-test-keeps-recorded-overrun-on-failed-read (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
