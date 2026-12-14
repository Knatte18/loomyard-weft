```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's changes agree with their surroundings.

**Sets left unchecked:** none. F3 is `decision`-class and outside the fix. F5 and F9 are single sites, checked from context.

**Findings**

1. **LOW**: `internal/gatecli/farmthrottle.go`, the `FarmBarLine` doc comment (unchanged text reached by the F6 change).
   - It says "A part that cannot be read is left out or reads as down, logged at Debug, since the bar is display only."
   - `throttleOf`, as changed, now logs an unreadable `throttle.json` with `logger.Warn`. `FarmBarLine` calls it directly, after the fix removed its own `logger.Debug` branch.
   - So the comment is false for the throttle part, and the bar push repeats the warning while the record stays unreadable.

2. **LOW**: `internal/reedengine/doc.go:230-231` and `internal/reedengine/barstate.go:18`, reached by the F7 change.
   - They say "A click on a toggle, an autonomy button or the farm field writes the bar signal BarSignalFileName." and "A toggle's click writes it once the state the toggle shows has changed, and the watchdog's bar push wakes on it."
   - `runFarmThrottleSet` now calls `requestPairedBarRefreshes` on every successful `on`/`off`, from a terminal too, for every hub in the machine's record.
   - Neither passage mentions that writer.

**Note, outside this change:** the button, Slack and RC click lines (`panebin.go:225`, `:250`, `:276`) still join their `cd` with `;`. The fix did not touch them.

**Tool calls** (6 used, no throwaway repositories created):
- grep for `host local|host farm|farm-throttled`: the other description sites for F4 were not in context.
- grep for statements about when a throttle applies (F2): docs and comments outside the files read.
- grep for `ChangeDirToWord` (F8): the sibling click composers had not been listed.
- grep for bar-refresh and click descriptions (F7): `reedengine` docs were not in context.
- grep for statements about how many farm machines a hub pairs with (F1): docs and comments across the repository.
- grep of the passages in `reedengine/doc.go`, `gatecli/doc.go` and `barstate.go`: only single matching lines had been seen.
