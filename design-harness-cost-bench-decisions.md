# Decide on Code-Review for darn light after the plain-session bench

`harness-cost-bench-decisions` · Note · feature

Depends on: [`harness-cost-bench`](design-harness-cost-bench.md)

## Report

`docs/research/harness-cost-bench.md`: two landed darn runs with profile `light` against one plain Opus session each, with no review.

## Findings that ask for a decision

- **Keep Code-Review on profile `light`, cut its cost, or skip it on some tasks.**
  The darn runs cost 3.6 times the plain sessions, $12.60 against $3.47.
  The writer alone cost about what a plain session cost, so $8.95 of the $9.13 difference is the review segment and the description.
  For that, the landed diffs fix 8 of the 12 applicable findings the plain diffs still hold, 5 of them MEDIUM,
  among them the reported mis-placement recurring on a full desktop and a takeover log that can name the wrong stacks file or none.
- **Weigh the BLOCKING catch.**
  The one BLOCKING finding was a defect of the darn writer's own design, which the plain session's design did not make.
  Review guarded against its own writer here, not against a defect a plain session would ship.
- **Run a larger sample before acting.**
  The study has two inputs and one plain sample each, and each finding was judged by reading the diff, not by a blind review.
