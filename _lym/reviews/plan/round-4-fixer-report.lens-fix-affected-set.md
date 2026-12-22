```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, that removing cards 25 to 29 covered every mention of them.

Unchecked findings: none. F18 to F22 share one set, so one search covered all five.

no findings

A search of `_lym/plan`, including the `lens-review*` files, and of `docs/benchmarks/test-cut-landing-fabric.md` for the removed cards' numbers, slugs and second-cut wording found no match. `_lym/landing` does not exist, so there is no change description to check.

Mentions remain in the decision record, the drive reports, the friction note and `_lym/loom/amendment.yaml`. They are run records outside the fixer's write surface, and they describe the removal or the earlier halt.

Tool call:
- One `grep` over the plan directory and the figures file, because my context held no search made after the removals.
