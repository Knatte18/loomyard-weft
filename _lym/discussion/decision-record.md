## Goal

```markdown
## Why

The test-cut project replaces narrow tests with broad flows.
The policy already asks for few tests (the shipped stencil `contracts/stencils/loom/loom-fragment-test-economy.md`, `scribe:testing`),
but only review discipline holds it, and three things push the other way (operator, 2026-12-19):

- the red-first gate takes any new failing test, and a new `Test…` function is the easiest one to write;
- a review finding that asks for a test becomes one new test;
- no limit counts tests: the cost baseline counts processes, git calls and time, so tests without git grow freely.

## Change

- **Red-first and review text.**
  The darn red-first passage, the bug-entry fragment and the review rubrics say:
  a fix adds a row or an assertion to an existing table test or flow;
  a new top-level `Test…` function only when no test of that package covers the area, named in the change description.
  A review finding that asks for a test names the table or flow it extends.
- **A test count baseline per package.**
  Beside the cost baseline in the gate, record each package's count of top-level test functions and subtests the static scan finds.
  A rise past it fails the gate the way a cost rise does, with `lym gate baseline raise <package> --reason <why>` as the way out.
  The baseline is read from the parent branch, so a test-cut landing lowers it for every later run.
  The count is lym code, no LLM.
- **Docs.**
  `pattern/PATTERN-test-speed.md` and the heddle text the runs read state both rules once, pointing at the stencil.

## Done when

- A gate run whose diff adds a top-level test function to a package past its baseline fails with the raise as its way forward.
- The red-first and review texts carry the rule.
- Every gate passes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - count-rise-drops-cost-baselines (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-611711 -->
- Ruled by arbiter on 2026-12-19, on finding F5, at round 1 at Code-Bouncer of run test-growth-guard: Option (a): keep the one raise verb, so a test count rise also drops the package's cost baselines until the task lands. Do not add a count-only raise kind. The fixer adds a sentence to the test count section of pattern/PATTERN-test-speed.md saying the rise also drops the package's cost baselines until the landing sets them again.
<!-- /lym:ruling arbiter-r1-611711 -->
