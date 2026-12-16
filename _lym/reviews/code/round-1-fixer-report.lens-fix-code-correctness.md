```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness, checking the `Gate.Wait` change in `internal/hostwait/hostwait.go`, where the probe's time now counts toward `waited`.

**Findings**

1. **LOW, double count in the limit check.**
   - Changed text: `waited += g.Now().Sub(probeStarted)` before the `waited+remaining > longest` check.
   - `remaining` is computed from `readAt`, before the probe ran. After a failed probe of duration P, `waited` already includes P and `remaining` still includes the same P.
   - Example: wait of 10 min left, limit 10 min, probe takes 20s. The check sees 20s + 10 min > 10 min and refuses, though the wait really ends in 9m40s and fits.
   - This over-refuses by at most the probe time, which is the safe direction. Recomputing `remaining` after the probe (`record.Until.Sub(g.Now())`) would remove it.

2. **LOW, new accounting has no covering test.**
   - The fake clock in `hostwait_test.go:30` returns a fixed `c.now` that only moves on `Sleep`, so the added probe time is always 0 in tests.
   - Reverting the change would not fail any test.
   - Under the rubric this is not a finding on its own, since the break lands neither wrong code nor lost data. I note it only because the fix adds behaviour with no test.

Everything else holds:
- A probe that answers still returns the old `waited` and `NoteSuccess`.
- A nil probe skips the new block.
- `waited` never goes negative, because `Now` is monotonic in production and fixed in tests.
- Callers that read `waited` now see a more accurate figure.

**Throwaway repositories:** none created.

**Tool calls**
1. `grep` for `Now` fakes in `internal/hostwait` and `internal/gitexec/export_test.go`: my context did not show the test clock.
