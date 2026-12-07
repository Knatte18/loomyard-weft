```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings.

1. **LOW**: `_lym/landing/summary.md`, Design decisions, "The two farm flow tests keep their flows unchanged."
   The fix made this stale. It removed three rows from the fallback cases and four from the attempt rows, all of which run inside `TestFarmLeaseFlowsOnOneLiveFarm`.
   The same file's Changes section was reworded to "The split changed no flow or assertion" and now lists the removed rows, but this twin sentence was left as it was.

2. **LOW**: `_lym/landing/summary.md`, "Why the farm tests stay live", the `TestFarmLeaseFlowsOnOneLiveFarm` bullets.
   The section does not account for the "a passing farm run" fallback row. It names the attempt rows, the "no farm" row, the crash, shortage and budget re-run rows and the later flows.
   Evidence: `farmroute_integration_linux_test.go` still holds `{name: "a passing farm run", slots: 3, ...}`.

No other findings. No tool calls beyond the inherited context, and no throwaway repositories.
