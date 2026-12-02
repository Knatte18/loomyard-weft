```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on this diff. I listed each critical behaviour and the test that pins it, and checked for narrow or redundant tests.

**Critical behaviours and the tests that pin them**

1. **The deploy runs only once origin holds the landed tip.** The deploy runs after the push request and the wait, and a tip still missing at the bound is Stuck with no deploy.
   Pinned by `TestLand_DeployWaitsForThePush`, rows `TipOffOriginIsPushedAndWaitedFor` and `TipStillOffOriginPastTheBoundIsStuck` (`internal/battenshed/land_test.go:368`).
2. **A failed deploy retries exactly once, and only when origin lacks the tip.** A failure with the tip on origin surfaces unchanged.
   Pinned by rows `DeployFailedWhileTipOffOriginRunsAgainOnceOriginHoldsIt` and `DeployFailedWithTipOnOriginRunsOnce` of the same test. Both assert the exact deploy call count.
3. **A pause during the push wait is honoured.** Pinned by row `PauseDuringTheWaitIsHonoured`.
4. **Wiring:** `LandedOnOrigin` and `PushLanded` in battencli, and `Fabric.HeadOnOrigin`. No test pins them.
   This is no finding: a wrong read halts a landing as Stuck. It does not land wrong code, lose data or corrupt a record.
5. **A verify that writes no landing failure record removes the earlier one, so the fixer never reads a stale record as the current failure.** Pinned by the new timed-out row of `TestVerifyGate_CheckMapsVerifyResult`, which sets `staleRecord: true` (`internal/landingshed/verifygate_test.go:274-279`).
   The tiers-read-failure path reaches the same `clearFailure` call in `recordFailure`, so that row also stands for the reported case.
6. **The fixer run's spent halt names the judged verify's log, not a stale record, and says the call ran no test.** This is the path the issue reported broken.
   Pinned by the new `TestFixerRun_Outcomes` row (`internal/landingshed/fixerrun_test.go:287-304`). Its expected value is the literal `verify-2.log`, and it forbids the stale `verify-13.log` and the old way forward.
7. **A spent halt over an ordinary test failure keeps "fix the failure on the task branch".** Pinned by `finalize_gate_test.go:767` and `:810`, which run through the changed fixture: a failed tier summary line replaces the bare `FAIL`. That fixture change is no loosened check, because both rows still assert the old way forward.
   The spent halts of Finalize `endSpent` and Parent-Align `haltSpent` are covered only by `"verify-"` substrings (`parentalign_fixer_test.go:190, 301, 304, 443`; `finalize_verify_test.go:142`). A stale record's log would pass those too, but neither path is the one that broke, so this is no finding.

**Findings**

- **LOW, consistency:** `internal/battenshed/land_test.go:368`, rows `PushRequestFailureIsStuck` and `OriginReadFailureIsStuck` of `TestLand_DeployWaitsForThePush`.
  - These two narrow failing-step rows belong in `TestLand_FailingStepsAreStuckWithOneNotice` (`land_test.go:239`). That test's doc says it covers "every failing step", and it already holds the other waits' read-error rows (`PauseReadErrorInLandLockWait`, `PauseReadErrorInDirtyPrimeWait`) plus a re-entry check.
  - Fix: move the two rows there, each with its `onOrigin`/`pushErr`/`onOriginErr` setup and its reason substring, and drop them from the wait test.

No other narrow or redundant test, no tautological expected value and no loosened check in the diff's tests.

Tool calls:
1. Grepped the tests for `HeadOnOrigin`, `LandedOnOrigin` and `PushLanded`, the spent-halt texts, and the Land test list, to learn which tests pin the wiring and the spent halts. The manifest held no test files beyond the diff.
2. Read `TestLand_FailingStepsAreStuckWithOneNotice` (`land_test.go:232-300`) to judge whether the new failing-step rows duplicate a broad test the manifest did not show.

I created no throwaway repositories.
