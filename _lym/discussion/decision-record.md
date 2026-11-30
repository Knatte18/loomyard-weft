## Goal

```markdown
## Seen

Batched landing (`landing.batch_max: 3`) worked live on 2026-11-29: three batches landed at 13:07, 13:23 and 15:28, with no failure notice.
After 15:28 runs reached Finalize one at a time, so none batched.
From 2026-11-28 to 2026-11-30, `lym gate report` gave Finalize 91 landings, about 72,900 s of the 209,300 s of all gate wall time,
about 13 minutes of slot time per landing.
Gate slots are the hub's bottleneck.

## Idea

A run reaching Finalize estimates when each other run of the same parent will reach Finalize too.
It waits only for a sibling whose estimate falls within the window, so they land as one batch and share one Finalize gate;
when every estimate is past the window, it lands at once without waiting (operator, 2026-11-30).
A new key, such as `landing.batch_wait_min`, sets the window; 0 keeps today's behaviour.
How the estimate is made, such as from the sibling's current row and past row durations, is for the Discussion to settle.

## Trade-offs to weigh

- Each landing waits up to the window, and so do the tasks that depend on it.
- A batch whose gate fails bisects, which costs more gate runs than landing alone.
- The wait must not hold the parent lock.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - gather-unjoined-finalize-sibling-missed (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
