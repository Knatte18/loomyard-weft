```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of commit `cdba76bd7` and the change-description edits against their surroundings.

1. **LOW**: `_lym/landing/summary.md`, "To check by hand": "In the runs on the final code, without a key, tests that a gate runs also took 30 to 41 s."
   - Those are the `e328e33a8` runs, which are no longer on the final code.
   - The fixer changed the "On `e328e33a8`" line to say "the scripted fallback rows moved after it" and left this twin as it was.

2. **LOW**: `internal/gatecli/farmroute_integration_linux_test.go`, the `recordingLeaser` and `recordingLease` doc comments.
   - They say "passes every call to the real leaser" and "to the real lease".
   - `runFallbackCase` now also wraps `scriptedLeaser` and `scriptedLease` in them.

3. **LOW**: same file, the `fallbackCase` doc comment: "one tier run placed between the listener's farm and this machine".
   - Rows with `farm` set never involve a listener.

The research index and study text make no claim this change breaks.

Tool calls:
- One grep of `docs/research/README.md` and the 2026-12-07 report for farm-test claims, because my context did not hold their text.

No throwaway repositories created.
