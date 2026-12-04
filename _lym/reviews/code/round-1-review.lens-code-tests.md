```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it.

**Per critical behaviour, the test that pins it:**

1. **Runs that started more than `historyMaxAge` before `Placement.Now` count toward no run time.** This is the fix for the farm lock-out. It is pinned by the `TestChooseMachine` row `RunsStartedOverADayAgoCountAsNone` (`internal/gateslot/chooser_test.go:118-127`).
   - At the review base nothing is filtered by age. The farm's three `card` runs of 458 s give a farm figure of 458 s against 350 s here, so the chooser picks this machine. The row wants `MachineFarm`, the farm figure from the fallback of 7 s and a finish of 7 s, so it fails at the base for the cause it names.
   - With the bound, the 48-hour-old runs drop out and the farm falls back to its recent `batch` runs of the tier, so the row passes.
   - A bound below one hour would also drop the table's hour-old runs and fail the row, so the row also checks that recent runs still count.
2. **Records under the bound still count, with their old figures.** The `runs` helper now stamps `Start: ago(time.Hour)` (`chooser_test.go:28-37`), so every existing row runs with its records inside the bound.
   - Without the stamp the zero `Start` would fall before `since`, every figure would drop to 0, and almost every row would fail.
   - So the existing rows still check what their names say, and nothing about them is loosened: no assertion, tolerance or limit was widened or removed.
3. **The age bound also reaches the holders and waiters in `localWait` (`chooser.go:269`, `chooser.go:277`).** This is a side effect on a behaviour that did not break before and guards nothing critical in the rubric's sense. A missing row is no finding.
4. **The edge of the bound, a run whose `Start` equals `since`.** This is a single boundary case and guards nothing critical. A missing row is no finding.

**Narrow tests the diff adds:** none. The fix is a row in the existing table test `TestChooseMachine`, not a new top-level test.

**Findings:** none.

**Tool calls:** none. My inherited context already held `chooser.go`, `chooser_test.go` and the diff piece in full.

**Throwaway repositories created:** none.
