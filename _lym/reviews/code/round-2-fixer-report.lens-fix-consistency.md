```yaml
lens: fix-consistency
outcome: reported
```

No findings above LOW. Lens: fix-consistency.

1. **LOW** — `internal/shuttleengine/usagelimitwait.go:104`, the doc comment of `endOrAppendUsageLimitWait`.
   - The text after `//` is about 127 characters, over the 120-character line rule from `prose`.
   - Evidence: "returns waits with ended in place of the wait at its offset, or appended when none holds that offset."
   - Splitting it at the comma would fix it.

Twins I checked and found in agreement:
- **Load path:** `endLoadLimitWait` (`loadturn.go:400`) calls `finishUsageLimitWait`. It adds `waited` to both `run.deadline` and `run.deadlineExcluded`. After a failed begin write, `finishUsageLimitWait` now puts the ended interval in `run.state`. Wait's first `observePause` then excludes the same amount and no longer takes it back off.
- **`HoldAtUsageLimit`:** it uses its own `updateUsageLimitWaits` with `endUsageLimitWait`, and only ever ends a wait it recorded itself, so it needs no append.
- **`restoreUsageLimitWait`:** it reads only waits the record holds, so appending an ended one changes nothing there.
- **`beginUsageLimitWait` doc:** "the run's own deadline still counts the wait" now also holds after the wait ends.
- **Test row:** the harness's in-memory fallback is gated on `readOnlyRunDir`. No other row's behaviour changes.

Tool calls:
1. `grep` for the `endUsageLimitWait` and `endOrAppendUsageLimitWait` call sites: to find every twin. My context lacked a repo-wide search.
2. `Read` of `loadturn.go` lines 385–430: to check `endLoadLimitWait`'s deadline arithmetic. It was not in my context.
