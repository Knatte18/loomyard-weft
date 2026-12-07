```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and judge the tests the diff adds or changes.

**Per critical behaviour, the test that pins it**
1. **A routed Stuck's reason lands on its history entry, and the persisted `error` stays empty.** Pinned by `TestStep_BouncingStuckKeepsItsReasonOutOfTheError` (internal/shedengine/step_test.go:597-622). `TestRun_BudgetHaltNamesTheStuckThatRoutedThere` also pins it on `History[1]` (run_routing_test.go).
2. **The routed reason is cut to one line before it is stored and named.** Pinned by `TestRun_BudgetHaltNamesTheStuckThatRoutedThere`, whose producer reason holds `\n` and whose expected values are literals.
3. **The budget-halt text names the producer and reason of the Stuck that routed the run in, between the row and the way forward.** Pinned by `TestRun_BudgetHaltNamesTheStuckThatRoutedThere`, with the exact text checked on both `Result.Reason` and the persisted `Error`. This is the issue's regression and it broke before, so its own test is justified.
4. **The budget-halt prefix stays `ReasonBounceBudgetExhausted`, which `arbiterstop`, `driverules` and `ClassifyHalt` match by prefix.** Pinned by `TestRun_BounceBudgetExhaustion` (run_routing_test.go:226-266) and `TestStep_BudgetArmIgnoresProducerReason`, and by the exact text in item 3.
5. **On a running routed Stuck, `StepResult.Reason` carries the routed reason.** Pinned by `TestStep_BouncingStuckKeepsItsReasonOutOfTheError`.
6. **A routed Stuck that fires `pause_after` keeps the pause reason, and the routed reason does not overwrite it** (`loop.go` uses this reason to sort a condition stop). Pinned by the "a bounced Stuck fires at its OnStuck row" row of `TestStep_PauseAfterCondition` (step_test.go:753, 781-789). Without the `next == StateRunning` guard, `res.Reason` would become "" and the row would fail.
7. **The bouncer's re-bounce reason text changed.** Pinned by `TestBouncer_ReBounceProbesForALiveSeed` (bouncer_seed_test.go:406).
8. **Choosing only the latest routed-in entry (an entry with no reason names no cause), and keeping the older entry's reason on a fold.** No test pins these. They are message-choice corners: a break names the wrong cause but lands no wrong code, loses no data and corrupts no record, so this is no finding.

No narrow test the diff adds could be folded into a broad one. The new Run test is the bug's regression test. The renamed Step test is an existing test whose assertions changed in place; it pins the step reason, which the Run test cannot see.

**Findings**

- **LOW · consistency · internal/shedengine/step_test.go:626 (`TestStep_BudgetArmIgnoresProducerReason`)**
  The test's name says the budget arm ignores the producer's reason, and the diff makes that untrue for this test's own setup.
  The test self-bounces A→A with reason "producer reason". After the diff, the first Stuck stores that reason on its history entry, and the halt reads `bounce budget exhausted for A; A routed here stuck: producer reason; way forward: …`.
  The test checks only the prefix (step_test.go:640-645), so it still passes while the halt carries the reason its name says is ignored. It cannot tell the halting Stuck's own reason from the routed-in one, because both carry the same text.
  Evidence: run.go:442 (`routedInCause` in the budget arm), run.go:450-451 (reason stored on the routed entry), step_test.go:626-645.
  Fix: give the routed Stuck and the halting Stuck different reasons and assert the exact halt text, so the test pins that the halting call's own reason is dropped while the routed-in one is named. Rename it to say that.

**Tool calls**
- Listed the tests in run_routing_test.go, read step_test.go:594-660 and run_routing_test.go:226-268, and grepped for budget-halt text assertions. My context lacked the bodies of the existing budget-arm tests.
- Ran git show of step_test.go at the base to confirm `TestStep_BudgetArmIgnoresProducerReason` exists there unchanged. The diff pieces showed only its first line as context.
- Grepped the shedengine tests for `PauseAfter`, to find any test pinning the paused-while-routing reason; my context had none.
- Read step_test.go:740-799 (`TestStep_PauseAfterCondition`) to confirm its Stuck row pins the pause reason.

I created no throwaway repository.
