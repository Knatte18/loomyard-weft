```yaml
lens: code-correctness
outcome: reported
```

Task: correctness lens. I ran each branch the diff adds or changes with a concrete input.

**Cases run**

- **`refusalUntil`, live usage-limit block** (`BlockedUntil` = now+1h): returns the reason and `BlockedUntil`. Correct.
  - At the boundary `BlockedUntil` == now, `After` is false and the call falls through to the later checks. Correct.
- **`refusalUntil`, pacing off and not blocked:** returns `""` and the zero time. Correct.
- **`refusalUntil`, five-hour live reading:** used 99.5, reset now+1h, so `resetsIn` is 1h. The forecast is over 95, and it returns now+1h, the window's reset. Correct.
- **`refusalUntil`, five-hour window with no live reading:** the account has no readings, so `usage.Windows` is empty, `lacking` is false, `used` is 0 and `resetsIn` is 5h (forecast.go:178). The same holds when the reading's `ResetsAt` has passed (forecast.go:180-185).
  - With a burn of 30 points an hour over a 4h horizon, the forecast is 120, which is over 95. It returns now+5h.
  - That time is no window's reset. It moves forward on every call with `now`, and the refusal ends when the burn falls, not at that time. **Wrong.**
- **`refusalUntil`, seven-day window spent:**
  - `weekSpent` needs `used &gt;= 100`, and only a live reading sets `used` (forecast.go:184). So `resetsIn` is always the real reset there, and it returns now plus the time to the week's reset. Correct.
  - At the boundary `used` == 100 it refuses and returns the reset. Correct.
- **`refusalUntil`, fallback cap:** an unrated account with running ≥ cap returns the reason and the zero time, which shows as `none`. Correct per its doc.
- **`refusalUntil`, block and five-hour refusal at once:** a live block ends before the five-hour reset. It returns the block's end, which is the end of the refusal the line prints. Correct by its contract.
- **`refusal` wrapper:** the reason strings are byte-identical to the old ones, so `AdmitAccount` (accountadmit.go:36) and `orderCandidates` (pickorder.go:157) are unchanged. Correct.
- **`ShowAccounts`, mapped account, passed block, nothing refuses:** `until` is zero and the line prints `none`. Correct; this is the fix.
- **`ShowAccounts`, mapped account, passed block, pacing off:** prints `none`. Correct.
- **`ShowAccounts`, account no letter maps to, with a five-hour forecast over the target:**
  - The line reads "no letter of the hub maps to it, so no session of the hub runs on it, blocked until &lt;reset&gt;". `refusalUntil` runs whether or not the account has letters (accountverbs.go:206-216).
  - The time belongs to a refusal the line never prints. Questionable.

**Findings**

1. **MEDIUM, design.** At `internal/shuttleengine/claudeengine/forecast.go:241-245` (`refusalUntil`, five-hour branch), a five-hour refusal on a window with no live reading reports now plus the window's whole length as "blocked until".
   - This applies to a window never read and to one whose reading's reset has passed.
   - The reported time is no window's reset, and it slides forward with every call.
   - The doc comment at forecast.go:231 ("the reset of the window that refuses") and the one at accountverbs.go:150-151 both misdescribe this case.
   - Evidence: forecast.go:178 sets `resetsIn` to `statusLineWindowLengths[name]`, forecast.go:180-185 overwrites it only for a live reading, and forecast.go:245 returns `now.Add(five.resetsIn)`.
   - A fix should return the zero time when the window has no live reading (shown as `none`), or record that the window was fresh and report no reset.
2. **LOW, consistency.** At `internal/shuttleengine/claudeengine/accountverbs.go:206-216`, an account no hub letter maps to prints a "blocked until" time taken from a refusal its line does not state.
   - Evidence: `refusalUntil` runs before the `len(shown.Letters) == 0` branch, and `until` is formatted whatever that branch decided.

Tool calls: none. Everything came from context already read (forecast.go 1-260, the accountverbs.go `ShowAccounts` span, accountadmit.go and pickorder.go).
Throwaway repositories created: none.
