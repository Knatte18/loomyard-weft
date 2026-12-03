```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or changes, name the test that would fail if it broke, and report narrow or vacuous tests.

**Per critical behaviour, the test that pins it**

1. **The real Claude readers read the recorded usage limit as limited, as an API error with its text, and resetting at 2026-12-02T17:00:00Z.**
   Pinned by `TestCorpus_ReplaysEachTurnEnd/usage-limit-turn-end` through `checkCorpusUsageLimit` (`internal/shuttleengine/claudeengine/corpus_test.go`, new lines 385–410).
   The expected values come from literals in `case.yaml`, so the check is not tautological.
2. **A held fixer stays running past its timeout because its recorded wait extends the deadline.**
   This guards a held fixer against being killed as slow.
   Pinned by `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout` (`internal/gatefixer/await_test.go:211`).
   If the hold failed, no wait would be recorded and the row would read timeout.
3. **A non-limited turn end under a holder is judged asking, not held.**
   Pinned by `TurnEndNoUsageLimitEndedIsAskingUnderAHolder` (`await_test.go:126`).
   Its Stop names the cut transcript, so a wrong hold would turn the row into running.
4. **A turn start after the limited turn end holds nothing.**
   Pinned by `TurnStartAfterTheLimitedTurnEndHoldsNothing` (`await_test.go:219`).
5. **A failed hold counts as not held.**
   No test pins this any more; see F1.
6. **The usage-limited turn end the runner holds is running.**
   The row named for it no longer depends on the hold; see F2.
7. **Removing `APIErrorTurnEndSignalOfAUsageLimitIsHeld`.**
   The real engine always parses session signals, so row 2 now covers the same case.
   This is no gap.
8. **`accountkit.SeedHome` and `loadUsageLimitRecording`.**
   These are support code, not a critical behaviour, so no test is owed.
   A broken seed fails `SetAccount` in `newLimitFixture` at once (`fixture_test.go:243`).

**Findings**

- **F1 · MEDIUM · design · `internal/gatefixer/await_test.go:131-145` (`FailedHoldCountsAsNotHeld`)**
  - **Summary:** the row passes whether or not a failed hold counts as held, so it no longer checks what its name states.
  - **Why:**
    - The row removes `run.json`, so `HoldAtUsageLimit`'s `FindRun` fails.
    - `usageLimitWaited` reads that same missing record and returns 0 (`internal/gatefixer/await.go:159-165`).
    - If the failed hold were wrongly counted as held, `Await` would skip only `TurnEndedAfter`. That check never reads a StopFailure as a turn end anyway: it counts only `SessionSignalTurnStart` and `SessionSignalTurnEnd` (`internal/gatefixer/strand.go:139-146`).
    - Either way the outcome is the timeout.
  - **Assertion change:** the row now expects timeout where it expected asking, and no commit carries a `Loosened-Check:` trailer for that.
  - **Fix:** provoke the hold failure while `run.json` stays, for example an unreadable account file under the fixture's `AccountDir` through `permkit.Chmod`, so `SwitchAccount` errors.
    Then a failed hold reads timeout, while a wrongly held fixer would show a recorded wait and read running at twice the timeout.
    Otherwise rename the row to what it now checks: a hold error is swallowed with no warning.
- **F2 · MEDIUM · design · `internal/gatefixer/await_test.go:117-124` (`UsageLimitedTurnEndTheRunnerHoldsIsRunning`)**
  - **Summary:** the row is vacuous and duplicates row 2's coverage.
  - **Why:**
    - With the real engine, the limited StopFailure is a `SessionSignalAPIErrorTurnEnd`, which `TurnEndedAfter` never counts (`strand.go:139-146`).
    - Within the 2 s wait, an unheld fixer therefore also reads `StatusRunning`. The row would pass if the hold broke.
  - **Fix:** fold it into `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout`, which is the row that does depend on the hold, and drop this one.
    Alternatively, assert the recorded wait in the run record, through `shuttleengine.FindRun`'s `UsageLimitWaits`.

**Tool calls:** none.
**Throwaway repositories created:** none.
