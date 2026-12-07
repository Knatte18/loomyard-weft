```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's change set (F2, F4, F5, F6).

1. **LOW**: `_lym/landing/summary.md`, `## Design decisions`: "The added flows spent 0.09 to 0.62 s outside their subtests".
   - That range covers all ten split flows, not the added ones.
   - The 0.62 s is `TestFinalizeQueue_LandsABatch`, which keeps its old name. The five new names read 0.09, 0.10, 0.13, 0.21 and 0.24 s.
   - Evidence: the per-test table in the same file, read with the pairs listed under `## What changes`. "The split flows" would agree with both.

2. **LOW**: `_lym/landing/summary.md`, per-test table, `TestResumeVerb` base cell `0.4 / 0.00 (41)`.
   - The script's output was `-0.03`, and the fixer wrote `0.00` by hand. The section does not say that any figure was clamped.
   - Evidence: the `split.py` output row `| TestResumeVerb | 1.6 / 0.10 (41) | 0.4 / -0.03 (41) |`. The negative value comes from subtracting 41 rounded subtest times, or from overlapping subtests (unchecked). Either print the computed figure with a note or state the clamp.

The test-file change agrees with its surroundings. `makeBoardOriginRefusePushes` has one caller, in the parent-push flow, so the fixture copy in `queueHub.at` cannot lose the new flag.

No further tool calls. No throwaway repository created.
