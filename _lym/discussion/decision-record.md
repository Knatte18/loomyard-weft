## Goal

```markdown
## What was seen (2026-12-07)

A piecer sent to a stalled run nudges its agent with lym creel post and then reads lym creel log for the reply, spending an agent on a lookup. overrun-chase-live-gate stopped the reported case from sending a piecer at all, and left this part out.

## Idea

A lym-side nudge-and-await step in the dobby or the piecer verbs: lym posts the nudge, waits a bound, and reads and judges the reply itself.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - piecer-nudge-path-remains-for-unnudged-stops (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-5daf36 -->
- Ruled by arbiter on 2026-12-07, on finding F3, at round 1 at Code-Bouncer of run nudge-reply-read-by-lym: Accept the narrowing, option (a). The dobby's nudge-and-await before idle and row-overrun chases meets the entry's goal for the reported case, and the entry leaves the step's place open. The piecer's own nudge verb and the quiet run notice stay as they are in this run.
  Follow-up work outside the run, filed as the board note nudge-reply-read-followup-5daf36 (Lym-side nudge-and-await for the stops the dobby does not nudge first).
<!-- /lym:ruling arbiter-r1-5daf36 -->
