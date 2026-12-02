```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed, per the fix-proposal lens.

Findings:

1. **LOW**, `internal/shuttleengine/claudeengine/accountadmit.go`, `accountUsageOf`, the F9 change `shownWindow.UsedPercentage = window.used`.
   - For a read window whose reset has passed, the view now shows `0% used` next to the old reading's `ResetsAt` and `ReadAt`.
   - The line reads like "0% used, resets <past time>, read Nh ago", and `Stale` can also be set.
   - The old use no longer contradicts the forecast, but the stale reset time still shows beside the fresh figure.
   - This is the proposed change as written. The proposal also says to keep `ResetsAt` and `ReadAt` from the reading, so it is cosmetic.
   - Evidence: `accountadmit.go:107-113` after the edit, and `forecast.go:115` (`used` is 0 for a passed reset).

2. **LOW**, `internal/shuttleengine/claudeengine/sessionledger.go`, `recordLaunch`, the F8 change.
   - A launch whose stamps never carry activity keeps its reservation until the 10-minute lapse.
   - That bound is not enforced in `recordLaunch`: `pruneRecords` drops only reservations older than 24 hours.
   - The 10-minute lapse must be applied in the burn count (`openReservations`), which my context does not show.
   - If `openReservations` does not apply the lapse, the doc.go claim "one never dropped lapses ten minutes after it was made" is false, and a launch with no activity would count against its account for up to a day.
   - I did not verify `openReservations`.

3. **No finding** for F4. The new comment says the switch takes "the first unblocked logged-in account of the pick's candidate order for a session of no known kind". `accountswitch.go:95` calls `orderCandidates(forecasts, activeLaunch{}, pacing, now)` and then `pickAccount` with `loggedIn` and `exclude`, so the comment holds.

4. **No finding** for the F3 change, which removed the `reserveLaunch` writer.
   - The reservation type, the map, `openReservations` and `pruneRecords` stay, so the burn still reads reservations.
   - The seeded test writes the reservation directly through `updateCacheRecord`, so it still exercises the drop. The fixer's red-check showed it failing.
   - The remaining reservation-handling code still has callers.

5. **No finding** for the doc-key edits (F1) and the F2 constants.
   - The F1 keys match the settings list.
   - The F2 constants are in the same package.

Tool calls:
- `grep -n -B3 -A12 "orderCandidates" internal/shuttleengine/claudeengine/accountswitch.go`: to check that the F4 comment matches the call. My context showed only the first 50 lines of the file, which stop before the call.

No throwaway repositories created.
