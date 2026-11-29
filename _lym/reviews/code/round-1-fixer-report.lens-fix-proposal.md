```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed.

**1. LOW: F13's change (`stopsUnreadable`, and the `openFoundStop` early return in `internal/sheddriver/stopidentity.go`).** An unreadable record can still double-count a stop on routes where the driver does not step first.

- **Case:** a halted `failed` run has an entry-less stop already in the settle records, and the stop record is corrupt.
- **Path:** `openFoundStop` now returns early, but `resumeOpenAttempt` finds an open attempt. `settleStop` then calls `trackStop`, or its error path goes through `handBackAs` and `ensureTracked`.
- **Result:** `d.stops` reads as closed and empty, so a second identity opens. `CountAtRow` counts both `StopID`s.
- **Coverage:** neither `trackStop` nor `ensureTracked` reads `stopsUnreadable`. The new unreadable-record row uses `steps: 1`, where a new identity is correct, so it never reaches this route.
- **Weight:** the proposal covered only `openFoundStop`, so F13's premise ("that stop counts twice") is only partly resolved. Say so in the report, or accept it as a limit.

**2. LOW: F5's change (`stop.HaltStamp, stop.HaltKey = h.Stamp, facts.Halt` in `handBack`, `internal/sheddriver/drive.go`).** Nothing pins that the driver fills these fields.

- **Cause:** the proposed battencli test builds `sheddriver.Stop` by hand, and `driveHaltRun`'s `Notify` discards the stop (`func(_ Stop, line string)`).
- **Result:** deleting that assignment fails no test, yet batten's `Land` notice would lose its stamps again, which is F5's defect.
- **Remedy:** a driver test that records the `Stop` passed to `Notify` would close it.

I found no breaking case for the other proposals fixed as proposed (F1, F3, F6, F7, F8, F10, F11, F12, F15).

Further tool calls: none.
