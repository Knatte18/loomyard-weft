```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed.

Fixed-as-proposed findings I checked: F2, F3, F5, F6, F7, F8, F9, F10, F11, F12, F13, F15.

1. **MEDIUM. F13, `stoppedWhileCovered` in `internal/dobbyengine/pauselift.go` (`PausedSince.Truncate(time.Second)`).**
   - **Problem:** a run that stopped before the pause, in the same second, is now taken as its hand-back and resumed by the lift.
   - **Case:** the run fails at 12:00:00.2, the orch pauses it at 12:00:00.8, and the dobby first sees both on one tick. `StoppedAt` is 12:00:00, which is not before the truncated `PausedSince`, so `HandBack` is set. Before the fix it was left alone.
   - **Text now contradicted:** `_lym/landing/summary.md` says "a run stopped before the pause must never be resumed by its lift", and its "left alone" list includes "a run that was already stopped when the pause began". The new "compared to the second" clause sits next to both without qualifying either.
   - **Way out:** history times carry no sub-second, so the two orders cannot be told apart. Either keep the strict comparison and dispute F13 on those grounds, or keep the truncation and state the same-second exception in the summary where it makes the "never" claim.

2. **MEDIUM. F7, the comment on `ALiftPassThatLeavesTheRunRunningHandsItToNormalDriving` in `pauselift_test.go`.**
   - **Claim:** "a lift's pass over a driver that has not parked exits 0 with the run still running at Run-Shed."
   - **Problem:** that holds only for the awaiting-resume spawn (`internal/battenshed/innerrun.go:1049`), which retries `ErrChildNotParked`.
   - **Evidence:** the other `p.deps.Spawn` call, for a missing or unconfirmed running child (`innerrun.go:488-500`), has no not-parked case. It returns "spawn inner shed run (resuming this run retries the spawn)" as an error. A halted child goes to `haltedStep`, and I did not read that function.
   - **Fix:** narrow the comment to the path where it holds, or say the row pins only the dobby's side of a pass that exits 0 with the run running.

3. **LOW. F5, `contracts/orchrole/orch-role.md` item 2, the new "second exception" sentence.**
   - **Problem:** it says dobby resumes a run that stopped under a pause unless a hold covered it. A shed-paused run with a batten pause intent is not resumed either.
   - **Case:** the run is under a hub pause, the orch runs `lym batten pause <slug>`, and the hub pause lifts. `liftResumable` returns false on `PausedByIntent` (the `ARunAPauseIntentStillHolds` row), while the role text says dobby resumes it.
   - **Fix:** add "or a `lym batten pause` still holds it".

I found no breakage in the F2, F3, F6, F8, F9, F10, F11, F12 or F15 proposals.

Tool calls:
- `sed` of `innerrun.go` spans plus a grep for `PauseIntent` writers: my context had neither the not-parked handling nor where the intent is set.
- Grep of `innerrun.go` for spawn calls and not-parked handling: needed to see whether other spawn sites retry.
- Read of `innerrun.go` lines 423-602: needed the first-spawn arm's error handling.
