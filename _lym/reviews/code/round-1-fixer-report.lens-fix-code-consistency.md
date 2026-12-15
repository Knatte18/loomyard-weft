```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the consistency of the F1, F3 and F5 fixes with their sibling sites. I found one stale doc.

**LOW — `docs/reference/claude-accounts.md:146-147`.**
- **Changed text:** "The rate is the orchs' share of the seven-day rise over the samples of the window's period, per hour of wall time, so hours no orch ran count as hours they used nothing."
- **Problem:** The F3 fix starts the wall time at the earlier sample of the first pair that counts an orch. The fix updated the `orchWeekRate` doc comment and `_lym/landing/summary.md`, but this reference doc was left as it was.
- **Why it's stale:** It still reads as if hours before the first orch ran count too.
- **Fix:** Reword it to say the hours before an orch first ran in the period do not count.

**Sets checked, no finding:**
- **F1:** No other exact `== agentname.RoleOrch` or `Kind == "orch"` comparison remains in `internal/shuttleengine`.
- **F5:** `orchWeekRate` is read outside `forecast.go` only at `accountverbs.go:236-238`, which the fix changed.
- **Config key:** Nothing in `doc.go:189` or `pacing.go` depends on the wall-time start.

**Tool calls:**
1. I grepped `internal/shuttleengine` for exact orch-kind comparisons. My context lacked a repo-wide search for this set.
2. I grepped docs and templates for wall-time or first-sample wording. My context lacked the sibling docs.
3. I grepped for other `orchWeekRate` readers. My context lacked any caller search outside `forecast.go`.
4. I read `docs/reference/claude-accounts.md:140-155` and grepped `orch_reserve` in `pacing.go` and `doc.go`. My context lacked the doc text.

I created no throwaway repositories.
