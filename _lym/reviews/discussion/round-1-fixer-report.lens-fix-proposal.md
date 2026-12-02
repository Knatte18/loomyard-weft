```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal the fixer carried out, under the fix-proposal lens.

Proposals checked: F1 (verdict-class mechanism), F2 (mixed result), F3 (un-narrowed Finalize), F4 (touched set), F5 (verdict of a failed re-run), F6 (separate re-run field), F7 (no environment rerun or fallback), F8 (route and slots), F9 (`-count=1` pin), F10 (older-machine window), F11 (fixture margins), F12 (moved pin). F4, F6, F9, F10, F11 and F12 hold. Findings:

1. **MEDIUM** — F1's "never ... bisected" applied to the queue-batch Finalize chain gate (D4 verdict-class paragraph and Bound).
   - Summary: halting the batch on a budget-only chain result charges the batch's leader for a package another member's run touched. That breaks D3's rule that only the run that changed the package pays.
   - Case: runs A (leader), B and C are batched, and B adds slow tests to package P. The chain commit's diff from the parent touches P, so P fails over budget and the result is budget-only.
     - Under the fix, `leadBatch` returns `true, halt(ctx, finalizeName, reason)`, the same as the `Unjudged()` branch at `internal/landingshed/finalize_batch.go:160-161`. A's Finalize halts on B's package, and with no bisection nothing names B.
     - Better: on a budget-only chain result, return `false, nil` so each run lands alone. The doc comment at `finalize_batch.go:105` says "A false answer leaves the caller to land alone". Each run's own Finalize then judges its own touched set.

2. **MEDIUM** — F5's "its package gets no budget finding, per D2's rule for a failed package, and the result is no budget-only result, so it takes the existing path" (D3).
   - Summary: a test that fails by chance in the budget re-run lets an over-budget touched package through the landing gate. D3's Bound does not list this escape.
   - Case: touched package P measures 90 s against a 60 s budget, and the re-run fails flakily on test T.
     - The call fails on T alone, and P carries no budget finding.
     - The landing flaky rerun, `rerunTestFailure` (`internal/landingshed/verifygate.go:398-416`), runs `FailedTestsCall` for T alone. That passes, and the pass is returned, so the run lands with P over budget and never flagged.
     - F2's new rule, that a rerun keeps the first run's budget findings, does not help: the first run's result held no budget finding.
     - Fix: when the re-run fails on a test, keep P's first measurement as a budget finding beside the test failure. That makes the result mixed, so F2's rule carries the finding through the flaky pass. D2's failed-package rule covers a package whose run failed, not one whose first run passed.

3. **LOW** — F8's "It takes the route of the tier run it follows and holds that run's slots: the tier run's own local slots, or its farm attempt", and the `PATTERN-gate-slot` constraint "adds no other slot holder".
   - Summary: today a farm attempt's lease is released when the attempt ends. A re-run "in its farm attempt" therefore needs the lease kept past the attempt, which the record does not state.
   - Evidence: `runFarm` releases the lease in `defer release()`, and explicitly before `rerunAfterFarm` (`internal/gatecli/farmroute.go:112-117, 146`). Even the existing farm rerun takes a new local lease through `acquireSlot` (`farmroute.go:174-178`).
     - Without a stated "the farm lease is held until the budget re-run ends", an implementer has to take a new lease, which is another slot holder.
     - Fix: add that sentence to D3.

Tool calls:
- Read `internal/gatecli/farmroute.go:100-200` and grepped the run record's narrowing fields: my context did not have the farm lease's lifetime, which F8's proposal depends on.
- Read `internal/landingshed/finalize_batch.go:100-154`: my context lacked the halt and land-alone return of `leadBatch`, which finding 1's case rests on.

No throwaway repositories were created.
