# Research: bench the Weaver under the refitted dag weights, with a review

Adds `docs/research/weaver-bench-quality-review.md`, its review in `docs/research/weaver-bench-quality-review/review.md`, and an entry in `docs/research/README.md`.
No code changes.

One Weaver run of the landed plan `launch-manifest-parity` with shipped defaults, then one review checked against the landed code.

- **Batches.** 6 for the 9 cards; the weights from before the refit would make 4 of the same plan.
  That second figure is computed from the batcher, not run.
- **Peaks.** 3 of the 6 batches peaked over the 200k budget, at 308k, 446k and 367k, each estimated between 181k and 209k.
  The refit did not keep peaks under the budget on this plan.
  The three made 1.5 to 2.7 times the estimated model calls and added more per call than the estimator's 6.9k.
- **Cost.** $13.71 for the row, about $0.35 of it a cache rewrite after a hibernate.
  The earlier tuned run cost $9.53 in 4 batches, but on another plan, so the two do not show what the smaller batches cost.
- **Test time.** 536 s of test runs, with no wait for a test slot.
- **Review.** 15 findings, 4 blocking, all 4 breaks of the named-constant rule.
  The landed code has 7 of the 15, has 2 in part and does not have 6.

Design decisions:

- The second plan is `launch-manifest-parity`: it has nine cards, and its Webster figures were already recorded, so no Webster run was made.
- The review keeps the archived decision record and plan as its answer key, as earlier benches did, so its counts compare with theirs.
  The comparison with the landed code is a separate pass over each finding.

## Merge danger

**Door:** two-way
**Blast radius:** docs
