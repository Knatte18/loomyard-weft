```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1–F4) through the fix-proposal lens.

**LOW — F3 lets a live driver's pre-status window spawn a new first pass on every tick**
- Changed text: `internal/dobbyengine/starts.go` `firstPassExited`, `case exit.Code == PassExitCovered || exit.Code == PassExitDriverLive:`. The new `DriverLive` row in `starts_test.go` asserts "an immediate second start" for it.
- The case: a hand `lym batten run` takes the run's driver lock but has not yet written its status file. The dobby's first pass exits 82 and leaves no start record and no `NextTry`. Nothing in `startReady` (`starts.go:191-250`) checks a released task's driver lock before it spawns. `readyToStart` excludes only covered tasks, so a covered first pass is only a race, but a driver-live one repeats. So on every tick of that window the dobby spawns a pass again. Each spawn logs `start &lt;slug&gt;` and records a `hubevents.KindRunStart` "started the run's first pass" event (`startFirstPass`, `starts.go:705-706`).
- The old path was one notice with a backoff. The new path is an unbounded hot loop for as long as the other driver stays before its first status write. That is short in the normal case, but it lasts as long as a slow network catch-up or Bolt pull before that write.
- One alternative: keep the backoff in `refusedStart` for exit 82 and skip only `recordRefusal`'s notice.

**LOW — F1's two-read order can keep a board answer for good when a pair's record disappears between the reads**
- Changed text: `internal/battencli/dobbyreads.go` `DobbyParents.Of`, which calls `fabricengine.ReadOriginFor` and then `hubgeom.ParentOf`.
- The proposal guards against a record that appears between the two reads, but not one that disappears. If a pair is torn down after `ReadOriginFor` returns found, `ParentOf` falls to the board answer (`ParentBeam`). `Of` then caches that answer in `c.known` for good, and `ForgetBoardAnswers` never drops it.
- If the entry has already left the board, that answer is `""` (the prime). The slug then reads as a prime run for the rest of the process in `DobbyLandings`, `MachineLandings` and `battenRunsWhere`. Before the change, `ParentOfRecorded`'s single read could not mix the two.
- The window is the first `Of` of a slug at the moment of teardown, which is narrow. Two ways to close it: cache as `known` only when `ParentOf` returns a non-board answer, or read the record a second time after `ParentOf` and require both reads to agree.

**F2 and F4:** no findings. The F2 rows pin the tick wiring, and the fixer's red-check showed the test fails with the forget removed. The F4 text matches `driverSettles` (`runwatch.go:300`: held lock, not running, not covered, no cancel marker).

Throwaway repositories created: none.

Tool calls:
- grep in `starts.go` and `passes.go` for `PauseCovers`, `DriverLockHeld`, `startReady` and `startFirstPass`: my context did not show what gates a first-pass spawn.
- `starts.go:190-252`: my context did not hold `startReady`'s loop, which shows that no driver-lock check comes before a spawn.
