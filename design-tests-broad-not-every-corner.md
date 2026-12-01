# Fewer, broader tests: patterns, rubrics and a per-package time budget

`tests-broad-not-every-corner` · Note · enhancement, pattern, gate, testkit, stencil, burler, loom

## Operator decision (2026-12-01)

Tests stop covering every corner one by one.
The repository keeps fewer, broader catch-most tests;
a test of its own is kept only for a case that broke before or that guards something critical.
The operator owns the patterns and approves rewriting them to say so.

## Seen (2026-12-01)

Go test time in gate runs grew over the last two to three weeks, and repeated runs to cut it, seven tapestries on `fabricengine` among them, never brought it down.
`lym gate report` shows the time per tier run not falling: finalize about 161 s on 2026-11-27 to 11-29 against about 316 s on 12-01, darn-write 85 s against 120 s.
Each cutting run grew tests back in the same run, because the rules and reviews ask for one test per case:

- `PATTERN-refusal-way-forward` asks that every new refusal land with a test that reaches it and asserts its message.
- The review rubrics turn a missing test into a BLOCKING finding,
  as in `risk-tier-by-paths`'s round 2 F18, two refusals without a message test.
- A fixer answers such a finding by adding a test.

## Idea

- Rewrite the test rules in the patterns, `PATTERN-refusal-way-forward`, `PATTERN-test-speed`, `PATTERN-fabric-core`'s Tests section and any other that asks for one test per case,
  to the operator decision above: one broad test reaches many behaviours and refusals, and no rule asks for a test per refusal, branch or key.
- Rewrite the review rubrics (`loom-rubric-code-review`, `loom-rubric-plan-review`, `loom-rubric-discussion-review`, `burler-fix-check-rubric`, `harden-rubric-review`)
  so a missing test for a single case is never BLOCKING, and a review may ask to merge or drop narrow tests.
- Give each Go test package a wall-time budget the gate checks, 60 s, so the bound holds mechanically rather than by agents' memory:
  a package over its budget fails the gate, and a package already over it is listed and turned on once a cutting task brings it under.
- Cut the slowest packages in deletion-only tasks, ordered by the per-package times the investigation of 2026-12-01 finds.
