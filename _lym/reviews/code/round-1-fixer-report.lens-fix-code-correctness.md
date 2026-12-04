```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`expected`, the retained history passed to `localWait`, and the changed test rows).

**Findings**

1. **LOW**: `internal/gateslot/chooser.go`, `retained := newRunHistory(p.Records, p.Host, time.Time{})` and the comment above it (also the matching "Design decisions" bullet in `_lym/landing/summary.md`).
   - **Summary:** The retained history changes holder and waiter figures even for tiers that do have recent runs. Old short runs can then outvote recent long ones and understate this machine's wait.
   - **Evidence:** `latest` takes the newest `historyRuns` (20) records of whatever history it is given. With 3 local runs of a key at 350 s in the last day and 17 older ones at 100 s, a holder of that key now reads as 100 s. The bounded history gave 350 s.
   - **Bound on the harm:** This matches how holders were read before the task's diff. The comment is true against "no figure" (the F3 case), but not against the recent figure that the bounded history gave.
   - **Possible change:** Use the retained figure only when the bounded one is 0, or accept it as it is.

**Checked with no finding**

- **`expected`, mirror case:** local `card` runs 48 h old, local `batch` 7 s, farm `card` 100 s. Both hosts get 100 s.
- **`expected`, row `FewerThanThreeOfTheKeyTakeEveryKeyOfTheTier`:** local gets 55 s and the farm 50 s. Swapping the host order in the any-key loop would break the row, so it still pins that step.
- **`expected`, no runs anywhere:** the result is 0.
- **Zero `since`:** `newRunHistory` keeps every record that passes the other filters.
- **Callers:** `localWait` has its signature unchanged and gets the retained history. The package's tests passed after the change, so nothing still refers to `hostFigure`.
- **Red check:** the new row and `RunsStartedOverADayAgoCountAsNone` both failed with the old order restored.
- **F3 coverage:** no row would fail if `localWait` got the bounded history again. Under the rubric the missing test alone is not a finding.

No tool calls made, and no throwaway repositories created.
