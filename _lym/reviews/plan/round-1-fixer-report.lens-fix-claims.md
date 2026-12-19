```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the plan edits, testing each added or rewritten claim against HEAD.

1. **MEDIUM.** `17-batten-cut.md`, step 3: "The wiring test's catch-up cases cover the `catch_up_` rows of `TestRunCmd_ResumeDispositions`".
   - The claim is false. Card 14 has catch-up cases only for the unreachable origin, a registration error and any other error.
   - The test also has `catch_up_that_handed_the_run_over_exits_owned_elsewhere` and `clean_catch_up_goes_on_to_the_reconcile` (`run_test.go`, about lines 350-365), which no card 14 case holds.
   - On this sentence the cut card could delete the test as covered and lose the hand-over refusal (`catchup.go:63-65`).
   - Either name only the three refusal rows, or add the two cases to card 14.

2. **MEDIUM.** `18-shed-innerrun-rules.md`: "the terminal cases of `TestInnerRun_BinaryChangeRestepsADriverlessGoChild` (… a spent cap, …)".
   - That test has no spent-cap case. `ARefusedSpawnWritesNoMarkerAndIsRetried` (`innerrun_halted_test.go:574-588`) refuses once with `ErrChildNotParked` and then succeeds.
   - `binaryRestepAttemptCap` does not appear in the file.
   - `AFailedSpawnIsRetriedUpToTheCap` (`:749`) belongs to `TestInnerRun_ResumeStopRestepsAFailedChild`, the resume re-step.
   - The cap row is new coverage, not a carried case.

3. **LOW.** `13-batten-arm-rules.md`: "A status decode failure is a plain error and no refusal (`arm.go:279-282`)".
   - The behaviour holds, but the cite is wrong. `refuseContinuePass` starts at `arm.go:533` and the decode return is at `:537-539`.
   - Lines 279-282 are in the `arm` function's area. The number came from the review.

4. **LOW.** `14-batten-tier0-rig-wiring.md`: "the helpers that hub needs moving into `rig_test.go`".
   - The hub helper `writeBoardHub` is declared in `startguard_test.go:471`.
   - The card's **Move:** list does not name it, so the move has no target entry.

The other added claims I checked against the context and the greps showed nothing to report.

Tool calls:
- grep for line numbers in `arm.go`, `runstall.go`, `innerrun_binaryrestep.go` and `innerrun_halted_test.go`, and for `writeBoardHub`: my context had those spans without line numbers, and not that declaration.
- read `innerrun_halted_test.go:574-592`: my context had only the subtest names.

No throwaway repositories were created.
