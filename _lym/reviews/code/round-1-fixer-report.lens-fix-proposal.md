```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out.

1. **LOW**: F9. The changed comment in `internal/loomcli/smoke_drivingsurface_test.go` says "That resume then starts from the state the steps left".
   - The code restores only `st.State = stepsLeft.State`.
   - The driver spawned by the failed resume runs until `killGoDriver`. Any `CurrentProducer`, `History` or `Error` it writes in that time stays.
   - In that case the follow-off resume starts from the steps' `State` value over the driver's other fields, not from the state the steps left.
   - This comes from reading the code. I did not observe such a write in a run.

2. **LOW**: F2. In `_lym/landing/summary.md` `## Figures`, the unchanged bullet "The tier2 run also runs the tier1 tests, so its count can fall only with tier1's." disagrees with the new table.
   - Tier1 fell 606 (7,763 to 7,157), while tier2 fell 1,234 (9,515 to 8,281).
   - So more than half of tier2's fall came from outside what the tier1 run counts.

I built no breaking case for the F3, F4, F7, F8, F10 or F6 proposals.

Outside my lens: F1, which is with the parent, quotes the superseded reachable figures of 6,307 and 7,433. The tree now measures 7,157 and 8,281, so the fixer-report should say so.

Tool calls:
- One `grep` for `"lint-tiers"` in test files, to check F6's "no longer asserted" claim. My context did not show which tests drive that verb.
