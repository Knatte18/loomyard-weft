---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer-report

F3 is `decision`-class and sits with the parent; no ruling on it reached this round.

## Changes

- **F1** (`f7c6ccab5`): the study's preamble `outcome` and its index entry's `Outcome:` line name the slug `ts-gatecli-task-gate`.
  The self-check later reworded both texts (see Self-check); they stay identical apart from indentation and line breaks.
- **F2** (`5869f4707`): the timeout row in `internal/gatecli/test_integration_test.go` takes `helperUnitEnv + "=3s"` again, with the comment the fix key gives.
  The commit carries a `Loosened-Check:` trailer citing call A01's 200 ms overrun at a load of 16.6.
  In `_lym/landing/summary.md`, the "1 s unit, not 3 s" bullet and the timeout-row measurement line are gone.
  A Design decisions bullet now says the row keeps 3 s because the stand-in must start and record itself before the kill.
  `lym loom validate-description` passes.
- **F4** (`366d03427`): the `joinMargin` comment now says that a runner the join did not renew would have ended by the time the call ends.
- **F5** (`91c962a42`): the heading at `pattern/PATTERN-test-speed.md:163` reads "Slow checks carry `//lym:only`".

Checks: `lym gate test --tier 1 ./internal/gatecli` filtered to `TestGateTest_LiveFlowsOverOneHub|TestGateTest_DetachedRun_FrontLifeCycle` passed 38 of 38.
`lym gate test --tier 0 ./cmd/lym` filtered to `TestResearchPreamble` passed 20 of 20 after the self-check's rewording.
`lym loom lint-comments --base 8697eb698` passed.
No test was added and no assertion changed, so no red-check applied.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: the summary's Design decisions bullet for the other 1 s row still said 1 s was enough for the same stand-in, which contradicted the new 3 s bullet.
  Fixed: that bullet now says only that the row is outside this change and keeps its unit.
- fix-proposal, LOW: once F2 restores 3 s, rank 4 is built only in part, but the outcome texts and the summary still called it built.
  Fixed (`bd709ca4b`): the preamble and index outcome now say rank 1, and rank 4 in part, with the computed join cap as the rank 4 part that ships.
  The summary's title, its opening line and its study bullet now say the same.
  A Measurements line now says the after calls ran the timeout row at 1 s, and that the 3 s unit adds back that row's 2 s.

## Disputed

None.

## Deferred

None.

## Rulings

None.
