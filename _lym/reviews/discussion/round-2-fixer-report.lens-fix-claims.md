```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked each claim the fix added or rewrote against the code at HEAD.

**[MEDIUM] D2 `sheddriver` bullet: two of the listed cases test `lastRestepAt`, not the new function**

Changed text: the new function "takes the count, the stamp, whether one was found, the read's error and the last re-step", and "Its `tier0` table holds the no-stamp, eleven-minute, five-minute, second-crash and failing-read cases of `TestGoDriver_Settle`."

The function gets the last re-step as an input, so its rows cannot reach two rules that `sheddriver.lastRestepAt` decides:
- In the eleven-minute case, a later `ResumeStop` re-step at +10 minutes "counts toward no cap, so it restarts no clock" (`internal/sheddriver/drive_test.go:419-420`). That exclusion is `!record.ResumeStop` in `lastRestepAt` (`internal/sheddriver/driverules.go:287`).
- In the second-crash case, the newest counted record wins (`record.At.After(last)`, same line).

No test calls `lastRestepAt` directly. The grep for `lastRestepAt\|repairCount(` in the package's tests matches only `repairCount` (`internal/sheddriver/driverules_test.go:180`).

The fix also dropped the old text's mention of rows for "the last re-step". Once D5 deletes the flow cases, the `ResumeStop` exclusion and the pick of the newest record are left with no row. That is the same run-state gap F1 raised, moved one function over. Two ways to close it: add `sheddriver.lastRestepAt` beside `sheddriver.repairCount` as a function that gains rows for these two cases, or have the new function take the settle records and the key instead of the last re-step.

**[LOW] D7: `--no-carry` does not ensure a cost is recorded**

Changed text: "run with `lym gate test --no-carry`, so a tier whose last green run covers the unchanged tree still runs and records costs."

`--no-carry` only stops a tier from being carried. The D7 text the fix left in place says a package the Go test cache answers still gets no cost (`internal/gatecli/counters.go`, `ratchet.go`). So "records costs" is true only for packages the cache did not answer, and the fallback D7 keeps covers the rest. The claim reads stronger than the code holds.

**Claims that hold:**
- The wake-restart decision sits inline in `facts()` (`internal/sheddriver/drive.go:782-788`), and its `>= wakeRestartGap` test is there.
- The `CompletedWake` read runs only when the repair count is above 0, and a failing read leaves the count.
- The no-stamp case exists: a zero `at` reads as no stamp (`internal/sheddriver/drive_test.go:185`).
- `Wait` is the exception (`pattern/PATTERN-shed-driver.md:45-46`).
- The flow rows exist in `TestGoDriver_Settle`: wait record, pause hold, hand-over order, successor spawn failure (`drive_test.go:251`, `:289`, `:307-309`, `:330`, `:375-388`).
- The two red-first diff cases need real git: they commit files through `gitkit.CommitFile` (`internal/loomshed/redfirstgate_test.go:254-255`) under `tiergate.Require(t, 1)`.
- `--no-carry` exists.
- `wakeRestartGap` is declared in `driverules.go:27`, so no constant leaves `drive.go`.

I created no throwaway repository.

Tool calls:
1. Grep of `lastRestepAt`/`repairCount(` uses in tests, the `wakeReading` type, and the flow cases' field names in `drive_test.go`. My context lacked the test helpers and the field names past line 445.
2. Grep of `redfirstgate_test.go` for its tier and how `changed` is built, plus the `CompletedWake` signature. My context lacked how the diff cases set up git and the seam's return values.
