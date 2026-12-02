# Patterns and review rubrics ask for few broad tests, never one per case

Tests stop covering every corner one by one.
The repository keeps fewer, broader catch-most tests;
a case gets a test of its own only when it broke before or guards something critical.
Critical means a break that lands wrong code, loses data, or corrupts a record or run state.

This changes text only, no Go code.
The old rules asked for one test per case, and the reviews enforced that:
`PATTERN-refusal-way-forward` asked that every new refusal land with a test asserting its message,
and the rubrics turned a missing test into a BLOCKING finding, which a fixer answered by adding a test.

## Patterns

- `PATTERN-refusal-way-forward` and `contracts/specs/refusal-spec.md`:
  refusals are tested broadly, one broad test driving a verb through the states a run produces and asserting each refusal message it meets.
  A refusal gets a test or a row of its own only when it broke before or guards something critical.
  A refusal no test reaches is never a blocking review finding.
  The raw I/O and wiring-guard exemptions stay.
- `PATTERN-test-speed`, Test economy:
  a broad test drives the public surface through many behaviors, branches and refusals.
  A missing test for a single case is never blocking, and no finding at all unless the case broke before or guards something critical.
  A review may ask to merge narrow tests into a broad one, or to drop a narrow test a broad one already catches.
  The section wins over `scribe:testing` and `scribe:golang-testing` where they differ.
- `PATTERN.md` index lines for both entries say the same.
- `PATTERN-fabric-core`'s Tests section is untouched: the planned fabric engine redesign rewrites it with the engine's test cut.

## Rubrics and stencils

- `loom-rubric-code-review`, `loom-rubric-plan-review`, `loom-rubric-discussion-review`, `burler-fix-check-rubric`, `harden-rubric-review`:
  a missing test for a single case is not a finding unless the case broke before or guards something critical.
  - `loom-rubric-code-review`: a finding for a missing critical-case test is MEDIUM at most, and a review may ask to merge or drop narrow tests.
  - `loom-rubric-plan-review`: a finding about a card that plans no test, or per-case tests, is never BLOCKING, and may ask to merge or drop narrow tests.
  - `loom-rubric-discussion-review`: a record that asks for no single-case test is not deficient,
    and the finding on a critical case is never BLOCKING.
    It also flags a Decision or acceptance criterion that asks for a test per case.
  - `burler-fix-check-rubric`: a fix that adds no single-case test, or that merges or drops narrow tests, is not a finding,
    unless it leaves a case that broke before or guards something critical uncaught.
  - `harden-rubric-review`: a missing test is never a finding by itself.
    A fault the drive found carries a regression test, as a row of an existing broad test where one fits,
    and a finding may ask to merge or drop narrow tests.
- `loom-block-plan-cards`: a card that prescribes a refusal still names the input that reaches it after every upstream check passes,
  but names a reaching test only for a refusal that broke before or guards something critical.

## Design decisions

- The patterns, the refusal spec and the review, plan-review, discussion-review and fix-check rubrics share one definition of critical.
  `harden-rubric-review` instead ties the regression test to a fault the drive found.
- Redundancy findings keep their rule that a finding names the existing test covering the behavior, so merging or dropping stays grounded.

## To check by hand

- `loom-rubric-plan-review`, "Reachability of a prescribed refusal":
  confirm a card whose named input an upstream check rejects reads as a finding that names that upstream check.
- Confirm the missing-test finding for a critical case is capped where the text says so:
  MEDIUM at most in `loom-rubric-code-review` "Test economy",
  and never BLOCKING in `loom-rubric-plan-review` "Test economy" and "Reachability of a prescribed refusal"
  and in `loom-rubric-discussion-review`.
  `burler-fix-check-rubric` states no cap for that case.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
