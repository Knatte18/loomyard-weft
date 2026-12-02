## Goal

```markdown
## Operator decision (2026-12-01)

Tests stop covering every corner one by one.
The repository keeps fewer, broader catch-most tests;
a test of its own is kept only for a case that broke before or that guards something critical.
The operator owns the patterns and approves rewriting them to say so.

## Seen (2026-12-01)

Go test time in gate runs grew over the last two to three weeks, and repeated runs to cut it, seven tapestries on `fabricengine` among them, never brought it down.
Each cutting run grew tests back in the same run, because the rules and reviews ask for one test per case:

- `PATTERN-refusal-way-forward` asks that every new refusal land with a test that reaches it and asserts its message.
- The review rubrics turn a missing test into a BLOCKING finding,
  as in `risk-tier-by-paths`'s round 2 F18, two refusals without a message test.
- A fixer answers such a finding by adding a test.

## Idea

- Rewrite the test rules in the patterns, `PATTERN-refusal-way-forward`, `PATTERN-test-speed` and any other that asks for one test per case,
  to the operator decision above: one broad test reaches many behaviours and refusals, and no rule asks for a test per refusal, branch or key.
  `PATTERN-fabric-core`'s Tests section is left to the Sketch `fabric-engine-redesign`, which rewrites it with the engine's test cut.
- Rewrite the review rubrics (`loom-rubric-code-review`, `loom-rubric-plan-review`, `loom-rubric-discussion-review`, `burler-fix-check-rubric`, `harden-rubric-review`)
  so a missing test for a single case is never BLOCKING, and a review may ask to merge or drop narrow tests.

This changes text only, no Go code, and runs before the other test-time work so later runs stop growing narrow tests.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - plan-review-upstream-rejected-rule-misread (class consistency, severity MEDIUM, open in rounds 1)
  - rubric-critical-case-finding-not-capped (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
