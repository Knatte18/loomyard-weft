```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals that the fix carried out (F1, F2, F4–F8).

Findings:

1. **LOW**: `sessionWindow` fallback (F2, `internal/kwinplace/homeread.go`).
   - **Summary:** the proposal falls back to another client's window even when the entry's own window is still open, so the finding's harm survives in that case.
   - **Case:** the entry's Konsole stays open on home B3, but its tmux client has switched to another session. A second terminal attached to this session is tiled on B4. No client sits under `entry.PID`, so the second terminal decides and the entry is rehomed to B4. A retile then finds the B3 window through `windowIn(snap, entry.PID, entry.Title)` and moves it, if its title still matches.
   - **Evidence:** the F2 `fix` justifies the fallback with "a session reattached from another terminal while the entry's window is closed", but neither the proposal nor the code (`if len(first) != 1`) checks that the window is closed.

2. **LOW**: row `AnEntryThatTookANewerWindowDuringTheReadIsLeftAlone` (F5, `homeread_test.go`).
   - **Summary:** the proposed stub calls only `RecordOpen`, which clears `SettledBy`. `!entry.Settled()` therefore catches the case alone, and removing `entry.PID != m.pid` leaves the row green.
   - **Why the PID check matters:** it is the only guard once the newer window has also settled. `Flow.Place`'s closing `Settle` (`flow.go:180`) runs outside the placement lock, for example after a "lock not free" failure while this read holds the lock. Losing the check would write the old window's desktop into the newer window's record.
   - **Evidence:** `places.go:117` sets `entry.SettledBy = 0`. The red check removed the whole condition, not the PID part. Adding `Settle(h.path, "t1", 77, "", h.now)` to the stub would cover it.

3. **LOW**: early return in `RecordMovedHomes` (F6).
   - **Summary:** `nil, nil` without any read reaches `r.failures.Recover` in `reedcli/homeread.go`. If a failure episode is open and every mode is then turned off, the log says "where the hub's windows stand reads again" although nothing was read.
   - **Evidence:** `read` calls `Recover` on every nil error.

I found no breaking case for the F1 skip condition, the F4 renumbering, F7 or F8.

I made no further tool calls and created no throwaway repositories.
