```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** Each change the diff makes, with what it affects outside its own lines, and whether the diff covers it:

- **`LaunchRoomKeeper.ReserveLaunchRoom(spec, expected)` signature:** the only implementer is claudeengine (`launchroom.go`). It has a test fake (`accountroom_test.go`), a test (`launchroom_test.go`), and docs in `shuttleengine/doc.go` and `claudeengine/doc.go`. No other engine implements it. Covered.
- **`Runner.SetLaunchEstimate` and the `UsageRecorder(l, historyPath, readers)` signature:** every caller (battencli `drive.go` and `wire.go`, gatecli `cardfixer.go`, loomcli `looparm.go` and `wiring.go`) passes `hubgeom.UsageHistoryPath` and sets the estimator. The test `sessionusage_test.go` is updated. Covered.
- **`admitAndReserve(... expected ...)`:** its two callers are `ReserveAccount`, which passes 0 (dobby's reservation, as the docs state), and `ReserveLaunchRoom`. Covered.
- **New refusal reason from `fitRefusal`:** it flows into `LaunchRoom.Reason`, the launch wait's `Reason`, the stderr line and the pick record. The `Forecast` stays the horizon text from `forecastText`. Partly covered; see finding 3.
- **New cache file `<hub>/_bolt/.lym/usage/session-history.json` and its lock:** `PATTERN-lym-files` background is updated (cache list). The `UsageDirName` comment in `lymdirs/dirs.go` and the docs for hubgeom, shedrun and docs/reference are updated. `refuseTrackedTree` accepts the lock, because the `.lym` segment clears the Bolt flag. `lymdirs/doc.go`'s exceptions sentence is not updated (finding 4).
- **Behaviour change: the seven-day window can now refuse a launch whose expected time is known:**
  - `docs/reference/claude-accounts.md:138` is not updated (finding 1).
  - `claudeengine/doc.go:140` is not updated (finding 2).
  - `forecast.go:260` (the `refusal` doc) still holds for `refusal` itself.
  - `forecast_test.go:139` concerns `refusal`. Covered.
- **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are present or needed. Test rows were extended, not loosened. No PATTERN changes are declared in the directive, so nothing is owed there. The one-line `PATTERN.md` entry for `PATTERN-lym-files` still holds as written.
- **Config key naming:** `claude.pacing.five_hour_target` is written in full in the docs, and the Go messages name no key. Covered.

Findings:

1. **LOW · consistency · `docs/reference/claude-accounts.md:138-140`**
   - Summary: the Admission section still says "The seven-day forecast refuses no session … short of its limit the week weighs only in the order", without qualification. The new paragraph at :193-205 now refuses a launch with a known expected time when the seven-day forecast passes its limit, so the two contradict each other.
   - Evidence: `docs/reference/claude-accounts.md:138`, :201-204.
   - Fix: qualify :138, for example with "on the horizon forecast; a launch with a known expected time is also held to the seven-day limit, below".
2. **LOW · consistency · `internal/shuttleengine/claudeengine/doc.go:140`**
   - Summary: the package doc says "The seven-day forecast refuses no session, but … at its limit does". The new lines :165-167 have the seven-day window refuse a fresh launch whose forecast to the session's end passes its limit.
   - Evidence: `claudeengine/doc.go:140`, :165-168.
   - Fix: qualify :140 to the horizon forecast.
3. **LOW · consistency · `internal/shuttleengine/claudeengine/accountreserve.go`, in `admitAndReserve`: `Forecast: forecastText(...)`**
   - Summary: for a launch refused only by the fit check, the wait, the stderr line and the overview show the horizon forecast (for example `5h 66%`) beside a reason that cites a different figure (`five_hour forecasts 114% …`). The docs say a waiting launch shows "with the forecast". A reader sees an admitting forecast on a waiting launch.
   - Evidence: `accountreserve.go` (outcome built from `forecastText`), `launchroom.go` (`launchWait{Forecast: reserved.Forecast, Reason: reserved.Reason}`), `docs/reference/claude-accounts.md:206-207`.
   - Fix: either say in the docs that the reason carries the session-end figure, or show that figure as the forecast for a fit refusal.
4. **NIT · consistency · `internal/lymdirs/doc.go:23-24`**
   - Summary: the package doc lists `UsageDirName` among the directories that "sit under a worktree's tracked LymDirName". The diff now also places it under the hub's `.lym`. Only the constant's own comment (`dirs.go:192`) was updated.
   - Evidence: `internal/lymdirs/doc.go:23-24`, `internal/lymdirs/dirs.go:190-193`.

Tool calls:
1. grep for implementers of `ReserveLaunchRoom`/`LaunchRoomKeeper`, docs naming the history, and seven-day "refuses no session" claims: needed callers and docs beyond the manifest.
2. Read `claudeengine/doc.go:128-170` and `docs/reference/claude-accounts.md:125-215`: to check the stated admission rules against the new behaviour.
3. Read `internal/lock/tracked.go`: to check whether the history's `path+".lock"` inside the Bolt checkout's `.lym` is refused.
4. grep for `UsageDirName` users and hub-scratch sweeps: to find other readers of the reused directory name.
5. Read `internal/lymdirs/doc.go:15-35`: to check the package doc's description of `UsageDirName`.

I created no throwaway repositories.
