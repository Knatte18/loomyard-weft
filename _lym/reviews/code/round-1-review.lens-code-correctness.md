```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, run each function and branch the diff adds or changes on concrete inputs.

**Functions and branches, the case I ran, and the result**

1. `loadUsageLimitRecording` (`internal/gatefixer/fixture_test.go:311-359`)
   - On the committed corpus: the marker is on line 2, so the cut file holds line 1 only, the "ok scribe:…" `end_turn` entry. **Correct.**
   - Marker on the first line: `LastIndexByte` returns -1, so the cut is the empty file. That cannot happen with the fixed data. **Correct.**
   - Two lines sharing a hook name: the map keeps the last one silently, while the guard's message says "want one … each". **Small mismatch (finding 1).**
   - `json.Marshal` reorders the keys of each rewritten line. The line is appended verbatim, and `ParseSessionSignals` sets `Raw` to that same line (`signals.go:131`), so `turnEndLineEnd` still finds it. **Correct.**
2. `newLimitFixture` (`fixture_test.go:235-259`)
   - `NewForWorktree` gets temp `Anchor` and `Board` dirs, and `SetAccount("A")` pins the row against the registry seeded from HOME.
   - `SetClock` runs before any spawn, so every run uses `runnerClock`. **Correct.**
3. `claudeReadingEngine` methods: plain pass-throughs to the real `Claude`. `HoldAtUsageLimit` probes `UsageLimitReader`, `AccountSwitcher` and `ActivityReader`, and gatefixer probes `SessionSignalParser`. All four are served by the real engine. **Correct.**
4. Real `SwitchAccount` on the limited StopFailure:
   - `readLaunchedAccount` finds no record in the fake run dir, so nothing is recorded and the machine-wide `recordBlocked` is skipped.
   - The worktree is named, and `row.pinOf(WorktreeTask)` gives "A". `accountSetting` returns the pin because `worktree.Account` is nil, and `readChoice("A")` is not auto, so it returns `(false, nil)`.
   - So it answers false because of the pin, not because of an error or a lack of other accounts. **Correct.**
5. Row `UsageLimitedTurnEndTheRunnerHoldsIsRunning`
   - Run: `SpawnedAt` is the epoch from `deps.Clock` (`spawn.go:146`). The hold reads the newest signal as an APIErrorTurnEnd and `TurnEndUsageLimited` reads true. The switch answers false, so a wait is recorded from 13:13:11Z to 17:00Z on the runner clock.
   - Await: `elapsed` is about 0 against a 2s wait, so the result is Running.
   - This mixes two time bases (epoch spawn, 2026 wait), which is harmless inside a 2s window. **Correct.**
6. Row `TurnEndNoUsageLimitEndedIsAskingUnderAHolder`
   - The Stop names the cut transcript, whose newest entry is the `end_turn`, so it is not limited. No `subagents` dir sits beside the cut, so no fork counts.
   - Not held, so `TurnEndedAfter` reads a Stop with no outstanding tasks and no stamp (At is zero), which counts at once. Result: asking. **Correct.**
7. Row `FailedHoldCountsAsNotHeld`
   - `run.json` is removed, so `FindRun` fails, the hold error is logged and the fixer is not held.
   - A StopFailure is not a `SessionSignalTurnEnd`, so it never reads as asking.
   - At 15:13:11 against a 13:13:11 spawn, `usageLimitWaited` is 0, so the result is timeout. **Correct as asserted.**
8. Row `UnendedUsageLimitWaitCounts…`
   - The wait is unended from 13:13:11 and `usageLimitWaited(13:13:11, 15:13:11)` is 2h. `elapsed` is 2h, which is more than 1h but not more than 1h + 2h, so the result is Running.
   - With `wait` = 0 the deadline equals now, so it polls once more and then returns Running. **Correct.**
9. Row `TurnStartAfterTheLimitedTurnEndHoldsNothing`: the newest signal is a TurnStart, so no turn end is found, nothing is held, no wait is recorded and the result is timeout. **Correct.**
10. `checkCorpusUsageLimit` (`corpus_test.go:385-410`)
    - `Line` 0 or past the end fails fatally, and an unparsable `resets_at` fails fatally.
    - `TurnEndUsageLimited` ignores `Kind`, so the hand-built `EventStop` is harmless.
    - The timestamp `2026-12-02T13:13:11.189Z` parses under RFC 3339 with its fraction. Oslo is UTC+1 in December, so local time is 14:13 and "6pm" is later the same day: 17:00Z. **Correct.**
11. Corpus replay of `usage-limit-turn-end`
    - No `skills`, so `consumed` is 0 and the inert engine runs. `ParseEvents` yields one turn end, the Stop, which reads held.
    - States: Stop gives idle-stalled/no-output, the UserPromptSubmit gives busy/turn, and the StopFailure gives api-error. `apiErrorText` takes the `error` field first, which is "rate_limit" (`signals.go:252-258`). **Correct.**
12. `accountkit.SeedHome`
    - A `MkdirTemp` failure is wrapped, and a seed failure is returned as is (same as the code it replaces).
    - `lymtemp.Dir` is the same process run dir that `tmuxkit.Main` later uses for `XDG_STATE_HOME` and removes at the end (`tmuxkit.go:124-155`, `590`). **Correct.**
13. gatefixer `TestMain`: when seeding fails it removes `lymtemp` and exits 1. When it succeeds, `tmuxkit.Main` owns removal. **Correct.**

**Findings**

1. NIT · design · `internal/gatefixer/fixture_test.go:334-357`: `loadUsageLimitRecording` keys the lines by hook name, so a second line of the same hook replaces the first without notice, while the guard's message claims "want one … line each". Evidence: `fixture_test.go:352` (`lines[hook] = …`) and `:355-356`.

No other correctness defects. One observation outside my lens, for the tests lens: under the real engine, a StopFailure never reads as asking. So the outcomes of `UsageLimitedTurnEndTheRunnerHoldsIsRunning` and `FailedHoldCountsAsNotHeld` do not depend on whether the hold happened (`strand.go:117-160`, `await.go:66-82`).

No throwaway repositories created.

Tool calls:
- Read `claudeengine/signals.go:85-145` (`ParseSessionSignals`) and grepped gatefixer `spawn.go` for `SpawnedAt`: my context lacked how signal `Raw` is set and which clock stamps the spawn.
- Grepped `tmuxkit.Main` and `lymtemp`: my context lacked whether SeedHome's run dir is the one tmuxkit points the state dir at and later removes.
