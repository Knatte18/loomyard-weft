# Patterns and review rubrics ask for few broad tests, never one per case

The repository keeps fewer, broader tests that catch most breaks.
A case, branch, refusal or key gets a test of its own only when it broke before or guards something critical:
a break that lands wrong code, loses data, corrupts a record or run state, or lets a refused step through.
The test rules and the review rubrics asked for one test per case,
and a missing test was a BLOCKING finding a fixer answered by adding a test,
so each run that cut test time grew narrow tests back.
This change rewrites that text only; no Go code changes.

## What changes

- `PATTERN-test-speed`'s test economy section opens with the broad-test rule and says it wins over the general testing skills,
  which ask to cover every path.
  It defines a broad test, the two reasons a case gets its own test, and when a missing test is a finding:
  never blocking, and no finding at all for an ordinary case.
  A review may ask to merge narrow tests into a broad one or drop them.
  A table of many items need not hold a row per item, and a review-fix test answers only a coverage gap as now defined.
- `PATTERN-refusal-way-forward` no longer has every new refusal land with its own reaching test.
  `contracts/specs/refusal-spec.md`'s reaching-tests section says the same,
  and names a correctness halt whose miss would land wrong code, lose data or corrupt state as the critical kind.
  Its two exempt kinds, transient I/O and wiring guards, still take no test at all.
- `PATTERN.md`'s index lines for both entries follow.
- The Code-Review rubric's test economy bullet adds a finding for narrow tests one broad test could hold.
  It keeps a missing-test finding only for a behavior that broke before or guards something critical,
  and states that any other missing test is no finding, so never BLOCKING.
- The Plan-Review rubric flags a card that plans a test or row per case one broad test could reach,
  and treats a card that names no test for an ordinary case as no finding.
  Its refusal reachability check still requires the input that reaches a refusal, but no longer a test per refusal.
- The Discussion-Review rubric adds a do-not-flag bullet for a missing test for a single case,
  and a finding for a record that asks for a test per case.
- The fix-check rubric stops counting a missing single-case test, or a merge or drop of narrow tests, as a finding,
  unless a critical or previously broken case is left uncaught.
- The hardener rubric says a missing test is never a finding by itself, and a fault a drive found carries its regression test,
  as a row of an existing broad test where one fits.
- The plan writer's card block, `loom-block-plan-cards.md`, asks a card that prescribes a refusal for a reaching test
  only when the refusal broke before or guards something critical, matching the Plan-Review rubric it is reviewed against.

## Design decisions

- `PATTERN-fabric-core`'s tests section is left as it stands; a separate fabric engine redesign rewrites it with its own test cut.
- The plan writer's card block is outside the rubrics the change names, but it asked for a test per refusal,
  and the Plan-Review rubric must not flag what the writer is told not to write, so both change together.
- The review lens library in `internal/lenses/template.yaml` still asks for a test row per branch in its `coverage` and `code-tests` lenses.
  `internal/lenses/config_test.go` pins those sentences, so changing them changes Go;
  this text-only change leaves them, and a follow-up is filed to rewrite them.

## Merge danger

**Door:** two-way
**Blast radius:** reviews
