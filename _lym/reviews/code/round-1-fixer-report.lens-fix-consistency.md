```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for consistency with its siblings and twins.

No findings.

- Every definition of critical now reads "wrong code, loses data, or corrupts a record or run state": `PATTERN-test-speed.md:290` and the four rubrics. `refusal-spec.md:47` carries the same list, and no copy of "lets a refused step through" remains.
- `refusal-spec.md:33` says "corrupt run state" in its halt table. It describes what a halt guards against and is not a definition of critical, so it stays.
- The never-BLOCKING caps in the code-review, plan-review and discussion-review rubrics agree with `PATTERN-test-speed.md:292` and `refusal-spec.md:48`. The fix-check rubric and the hardener rubric raise no critical-case missing-test finding that needs a cap.
- The plan-review Reachability bullet (F3) now gives the upstream-rejected rule its own subject, and `loom-block-plan-cards.md:51` agrees with it.
- The `PATTERN-test-speed.md:312` wording matches the critical rule at lines 289-293.

Tool calls:
1. grep across the repository's md, yaml and go files for the critical definition and "exactly as a missing one". The context showed only the files I read, so I used it to look for twins elsewhere.
