---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "fitRefusal now skips a window when rate * min(expected, statusLineWindowLengths[window]) passes the bound. The row ASessionThatAloneOutrunsAnEmptyWindowIsNotHeldToItsFit pins it, and the doc comment, the package doc and docs/reference/claude-accounts.md state the exception."
  - id: F2
    status: resolved
    answer: "ReserveLaunchRoom takes the holdsPending shortcut only when expected == 0. With a known time it judges the launch through admitAndReserve over ledger.withoutPending, keeps the ledger (and the reservation) on a refusal, and replaces the reservation on an admission. The added row in AReservationNoLaunchTookIsTheLaunchsRoom pins the refusal, and the doc comment, the package doc, the reference doc and the summary say the same."
  - id: F3
    status: resolved
    answer: "AppendSessionSpan removes a history that fails with state.ErrDecode and appends once more. The row AHistoryThatDoesNotDecodeIsStartedAnewByTheNextSpans pins it. The residual race is described under Rejected."
  - id: F4
    status: resolved
    answer: docs/reference/claude-accounts.md now limits the sentence to the seven-day horizon forecast and says a launch with a known time is held to the seven-day limit to its end.
  - id: F5
    status: resolved
    answer: The claudeengine package doc now says the seven-day horizon forecast refuses no session and that a launch with a known expected time is held to the seven-day limit to its end.
  - id: F6
    status: resolved
    answer: internal/lymdirs/doc.go now says UsageDirName also names the directory under the hub's never-tracked .lym that holds the session history.
  - id: F7
    status: resolved
    answer: The row ASessionOfOneHourFitsAtFiftyEight is gone from TestAccountForecast_FitRefusal.
---

The round's fixes make the changes the round-1 findings asked for, and the code agrees with the amended board entry.
The entry asks to judge every spawned agent by an estimate taken from earlier runs of its row, recipe and profile,
to admit it only where the window has room for that estimate, to wait for room otherwise, and to fall back to today's forecast when a row has too few earlier runs.
`lym gate test ./internal/shuttleengine/claudeengine ./internal/shedrun ./internal/shedadapters ./internal/shuttleengine` passed at tier0: 4070 passed, 0 failed, 10 skipped.

## Focus verdicts

- **`fitRefusal`, can a session be refused forever on an empty, idle account?** No.
  On such an account each window has `used` 0 and `burn` 0.
  `forecastAccount` sets `resetsIn` to the window's length for a fresh window, or to the time left to a live reading's reset, which is never more than the length.
  So the fit forecast, `rate * min(expected, resetsIn)`, is at most `rate * min(expected, length)`.
  The window is skipped whenever that product passes the bound, so a window that is not skipped always fits on an empty, idle account.
  `waitForAccountRoom` therefore ends once some account's windows reset and its other sessions stop burning.
  A seven-day window used close to its limit can hold a launch until the weekly reset.
  The entry asks for that, since it names the weekly window as one the agent must finish inside.
- **`ReserveLaunchRoom`, is a first launch with a known time judged by the fit check, and do the docs agree?** Yes on both.
  With `expected > 0` the shortcut is bypassed, and `admitAndReserve` calls `fitOrder` over the forecasts, which leave out the worktree's own untaken reservation.
  On a refusal the closure returns the original `ledger`, so dobby's reservation is kept and the launch's wait is recorded.
  On an admission, `judged` holds the new reservation in place of the old one.
  The doc comment, the claudeengine package doc, `docs/reference/claude-accounts.md` and `_lym/landing/summary.md` all describe this behaviour.
- **`AppendSessionSpan`, is an undecodable history repaired, and can the repair lose valid data or race an append?**
  It is repaired: `state.UpdateJSON` wraps `ErrDecode` only when unmarshalling fails, never when a read fails, so an unreadable file is never removed.
  The repair can race, though, as the Rejected section describes.
  The result is losing at most a few spans of a never-tracked cache, once, after the file has already been corrupted.
  That is not BLOCKING, and an incremental round raises only BLOCKING findings.

## Rejected

- `AppendSessionSpan`'s `os.Remove` runs outside the history's lock.
  Two appenders that both met the undecodable file can each remove it, and the second remove can delete the fresh history the first appender just wrote, dropping its span.
  A third appender that writes into the absent file between the two removes loses its span the same way.
  The loss is bounded to the spans written during one repair, in a cache that a fresh machine starts without.
  It corrupts no record and stops no run, so it falls short of BLOCKING and is not raised in this incremental round.
  Doing the remove under the same lock would close the race.
- Placing `UsageHistoryFileName` in `shedrun` and building the lock path as `path + ".lock"` breaks no `PATTERN-lym-files` rule.
  The single-declarer rule covers the `_lym` and `.lym` names, which `lymdirs` and `fabriclayout.HubScratchDir` supply.
  The ban on a lock beside its file covers tracked files only, and the history is never-tracked.
