```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals the fix carried out, looking for cases where the proposal itself is wrong or breaks something.

1. **LOW**: F1, `chosenSinceStart` in `lymnet/peerengine/gaming.go` and `Get-Playing` in `windowshost.go`. A pick can now be dropped while the program still runs, in a case the old rule kept.
   - When the report carries an age, the age replaces the same-name continuity rule completely.
   - The age is that of the earliest *surviving* listed process of the returned name. It is not tied to how long that name has been running.
   - Example: `game.exe` (or a folder-listed helper) runs as several processes. The operator picks a count, the program then spawns another `game.exe`, and the older process exits.
   - The next age is younger than `ChosenAt`, so `Overridden` turns false and gaming mode lowers the farm again. The old rule (`before.Overridden && before.Program == report.Program`) held it.
   - This breaks "wins until that program ends". One possible repair is to also keep the override when the report before was overridden, still counted and named the same program. That repair would then miss a real restart between two reports.

2. **LOW**: F1, `Send-Playing` with `chosenSinceStart`. The start estimate `now - age` moves from report to report.
   - `$age` is floored on Windows. `now` is read in WSL only after `wsl.exe` has started, so the estimate is late by the floor fraction plus that delay.
   - The delay can be seconds under load, such as while a game loads.
   - A pick made within that margin after the program started can be overridden on one report and not on a slower one, and gaming mode then comes back.
   - A WSL clock that lags after a Windows sleep and is then stepped forward has the same effect on a pick made during the lag. I did not verify that drift.
   - The window is narrow.

3. **LOW**: F1, `ChosenAt` compared with the program's start. A pick now overrides a program that was not listed when the pick was made.
   - Example: while `game.exe` already runs, the operator calls `lym peer gaming --program game.exe --cpus 16-31 --threads 24`.
   - `SetGaming` sets `ChosenAt = now`, and the next report's age puts the start before it. `Overridden` is true, so the limit just configured does nothing until the game restarts.
   - The old code did not override here, because `gamingHolds` was false with `GamingOn` nil. The same happens when the program is listed in a later call.

I found nothing that breaks in the proposals for F2, F4, F5, F6, F7, F8, F9, F10, F11 or F12, as far as they can be judged by reading. The Windows script was not run.

Tool calls: none. Throwaway repositories: none.
