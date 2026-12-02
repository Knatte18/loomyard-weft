```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function the diff adds or changes on a concrete input. I found no BLOCKING or MEDIUM defect, and three LOW findings.

**Functions and branches run (case → result)**
- `AdmitAccount`, unregistered number 9 with 1 and 2 registered → the format has three verbs (`%d`, `%s`, and the `%d` inside `accountRegisterCommand`) for three args. Correct.
- `AdmitAccount`, registered account blocked → the refusal names the block. Correct.
- `AccountOrder`, letters A and B both on account 1 → `hubCandidates` yields account 1 once with letter A. Correct.
- `forecastsOf`, candidates empty → nil. Correct.
- `accountLabel`, no letters → `[1]`; `[A B]` → `A, B [1]`. Correct.
- `accountUsageOf`, five-hour reading at 95% whose reset passed → `Read` true, `UsedPercentage` 95, `Forecast` 0 (fresh). Inconsistent; see F3.
- `accountUsageOf`, absent window → `Absent`, forecast 0. Correct.
- `windowFactText`, absent / not read / stale branches. Correct.
- `forecastAccount`, account with no readings → no window lacking, `used` 0, `resetsIn` the window's length, horizon `min(5h, length)`. Correct.
- `forecastAccount`, reading with reset in 4h → `used` from the reading, horizon 4h. Correct.
- `forecastAccount`, account that reported only `seven_day` → `five_hour` lacking. Correct.
- `measureRates`, 16-point rise, two launches of one key over 1h → share 8 each, active 2h, rate 8. Correct.
- `measureRates`, no rise over 20 minutes → `max(0,1)/(1/3)` = 3. Correct.
- `measureRates`, earlier sample with no active launch → skipped. Pair across a reset → skipped. Correct.
- `rateOf`, 10 minutes active against a 15-minute minimum → unrated. The kind and account fallbacks work. Correct.
- `refusal`, 50% used, 4h to reset, 8/h per run, first run → 82, admits. Second run → 114, refuses. Correct.
- `refusal`, seven-day window at 50%, 2/h, horizon capped at 5h → 60, then 70. Correct.
- `refusal`, no rate with 2 running at a cap of 2 → refuses; with 1 running → admits. Correct.
- `refusal`, pacing off → admits anything not blocked. Blocked → refuses whatever the pacing. Correct.
- `openReservations`, reservation aged 11 minutes → closed (`&lt;` 10m). Aged exactly 10m → closed. Correct.
- `weeklySpendScore`, week 40% resetting in 10h, five-hour at 85 resetting in 5h, 0.1 weekly point per five-hour point → reachable `min(60, 85×0.1)` = 8.5, score 0.85, lost 51.5. Correct.
- `weeklySpendScore`, week lacking → 0. Five-hour lacking → the whole headroom counts. Correct.
- `windowRoomScore`, five-hour at 40%, reset in 30 minutes → `(85−40)/0.5` = 90, which matches the test's "total 90". Correct.
- `roomScore`, every window lacking → 100. Correct.
- `orderCandidates`, mixed blocked and unblocked → blocked last, sorted by block end, then by number. Among unblocked: admitting first, then higher total, then lower number. The comparator is consistent across both groups. Correct.
- `pickAccount`, `[blocked 2, blocked 1]` with fallback → takes 2. Without fallback → none. Excluded or logged-out candidates are skipped. Correct.
- `nextAutoPick`, first logged-in candidate refuses → the reason ("no account with a login admits …") holds, since admitting accounts sort first. Correct.
- `newPickRecord` and `pickRecord.lines`, empty kind and model → "a session of no known kind". Correct.
- `ExplainPicks`, 0 / 3 / 15 picks → the message / 3 newest first / indices 14 down to 5. Correct.
- `resolvePacing`, `rate_span` 25h → refused, naming `claude.pacing.rate_span` and 24h0m0s. Target 0 → refused. Fallback cap 0 → refused. Unknown weight → refused. Negative duration → refused. Correct.
- `pacingConfig`, engine told no dirs → template; told dirs → layers. Correct.
- `reserveLaunch` and `recordLaunch`: the reservation id is the `sessionID` the status line passes as `--launch`, and its account is `strconv.Itoa(number)` in both places. Correct.
- Prepare failing after `reserveLaunch` → phantom reservation. See F2.
- Reservation dropped at a first stamp that carries no activity → the session counts nowhere. See F1.
- `recordPick`, ledger write fails → logged and the pick stands, as documented. Correct.
- `settleRow`, picked inside the closure with the account-file write failing → no record is written. Correct.
- `SwitchAccount`: the new `judgeAccounts` runs under the account-file lock, after `recordBlocked`, so the order sees the new block. The lock order is the same as the pre-existing `pickRow` path. Correct.
- `accountBlock.lines`, read error → "not read" line, retried after 30s; not kept → nil. Correct.
- `dobbyStatus`, accounts read error → added to `failures` and the other views still read. Correct.
- `readAccounts` struct conversion: `shuttleengine.UsageWindow` and `boardengine.HubAccountWindow` have identical fields in identical order. Correct.
- `ShowAccounts`: indexing `accountWindows[i]` follows `forecast.windows` order. Correct.
- `claudecli` `--explain`: swaps in the `ExplainPicks` method value. Correct.

**Findings**

1. **F1. LOW · design** · `internal/shuttleengine/claudeengine/sessionledger.go` (`recordLaunch`, `delete(ledger.Reservations, launch)`)
   - Summary: the first stamp drops the reservation even when the stamp's `LastActivity` is zero. `activeLaunches` skips an entry with zero activity, so between that stamp and the session's first activity it counts in no burn. That reopens the double-pick gap the reservation exists to close.
   - Evidence: `sessionledger.go` `recordLaunch` deletes unconditionally; `activeLaunches` requires `!entry.LastActivity.IsZero()`.
2. **F2. LOW · design** · `internal/shuttleengine/claudeengine/claudeengine.go:242` and `command.go:508` (`reserveLaunch` call sites)
   - Summary: the reservation is written before the rest of Prepare and OpenLaunch (prompt path, status-line build, …). A launch that then fails leaves an open reservation burning the account's forecast for up to ten minutes.
   - Evidence: the diff hunks at `claudeengine.go:239–242` and `command.go:505–508`; the later error returns follow it.
3. **F3. LOW · design** · `internal/shuttleengine/claudeengine/accountadmit.go:107–119` (`accountUsageOf`)
   - Summary: for a window whose reset has passed, the view shows the old reading's use (for example "95% used, resets &lt;past time&gt;") next to a forecast computed as a fresh 0%. The overview and README rows then contradict D8's "a passed reset reads fresh".
   - Evidence: `accountadmit.go:113–115` copies `reading.UsedPercentage` whenever the window was read; `forecast.go:171–176` sets `used = 0` once the reset has passed.

**Tool calls**
- grep of `accountRegisterCommand`, the `statusLineLaunch` construction and `accountLaunch`: to check the `AdmitAccount` format verbs and that the reservation's id and account match what the status line stamps. The manifest held neither definition.
- `accountswitch.go` 65–92, `statusLineAccount` and `accountLaunch`: to run `SwitchAccount`'s closure before the new hunk, and the account id form. The manifest showed only the changed hunk.

No throwaway repository was created.
