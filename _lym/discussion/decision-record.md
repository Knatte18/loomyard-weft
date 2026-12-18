## Goal

```markdown
`lym gate report` folds the counts of the local rerun, which reruns the tests a farm call skipped for a missing host capability, into the farm call's record. So the added cost of that rerun, in tests and test binaries, cannot be read from the report. Run farm-skipped-tests-run-local had to state its Measure as a projection from one call's logs for this reason. Giving the rerun's tests run and test binaries started their own fields in the run record and report would let a later landing read that cost directly.

The arbiter of run farm-skipped-tests-run-local left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the log-derived figure as the Measure. The fixer rewrites the Cost section of the landing summary to state it as a projection from call 1797452787313008557-815929. It names what that projection says: 19 more top-level tests in four packages, and two more test binaries (internal/proc and internal/reedengine), each built, vetted and run. It quotes the `lym gate report` counts the section already cites (45,030 passed, 163 skipped). It says the report folds the local rerun into the farm record, so no post-change reading can show the rerun separately.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - skipped-rerun-misses-killed-or-reskipped-cost (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
