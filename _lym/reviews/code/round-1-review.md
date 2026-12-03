---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/events.jsonl:1
    summary: "The new case's events lines are hand-written (events_reconstructed: true), and gatefixer's rows that replace the stand-ins now answer from them, which PATTERN-test-stand-ins forbids"
    fix: "Choose one. (a) Replace events.jsonl with recorded hook lines of a real usage-limited turn end (a Stop, a UserPromptSubmit and the StopFailure Claude Code writes at the limit), cut and scrubbed, and set events_reconstructed to false with an events_note naming the run they came from. A search of this hub's .lym/shuttle run directories on this machine found no StopFailure line of a usage limit, so this needs a run directory from another machine or the next time an account hits its limit. (b) Accept the reconstruction: the run's parent records that decision, and the change description names the departure from PATTERN-test-stand-ins (what a stand-in answers is recorded, never written by hand) and the reason, that the source run directory was removed. The StopFailure's error value rate_limit, and the fields of the UserPromptSubmit, are unverified against what Claude Code writes."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatefixer/await_test.go:131
    summary: FailedHoldCountsAsNotHeld now passes whether or not a failed hold counts as held, and its expected reason changed from asking to timeout with no Loosened-Check trailer
    fix: "In the FailedHoldCountsAsNotHeld row, drive a turn end whose transcript reads limited but which TurnEndedAfter counts. Give usageLimitRecording a fourth field, limitedStop: the recorded Stop line rewritten in loadUsageLimitRecording to name the whole transcript, not the cut. In the row, remove run.json as now, append recording.limitedStop with appendEventsLine, leave both clocks where they are, and set wantReason back to DeadReasonAsking. A failed hold then reads asking, while a failed hold wrongly counted as held skips the asking check and reads running. Update the row's comment to match, and the summary's design-decisions bullet on this row. Unverified: that the row fails once holdAtUsageLimit in internal/gatefixer/await.go reports a failed hold as held; break it there by hand once to see."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatefixer/await_test.go:117
    summary: UsageLimitedTurnEndTheRunnerHoldsIsRunning passes whether or not the runner holds the fixer, since TurnEndedAfter never counts the StopFailure, so its name states a behaviour it no longer checks
    fix: "Delete the UsageLimitedTurnEndTheRunnerHoldsIsRunning row from TestAwait's tests table. UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout already reads running only when the hold recorded its wait. Unverified: that no other row pins a held fixer within a short wait. None was found in await_test.go."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/case.yaml:3
    summary: "source.transcript keeps the encoded home path -home-knatte-Code-loomyard-LYMHUB-loom-stop-races, though the board entry asks that no path under the home directory stays and the case's own transcript_note says none does"
    fix: "In case.yaml, set source.transcript to <numbered account config dir>/projects/<project dir of the loom-stop-races worktree>/26af5882-2ed5-45f1-a7c5-1d496f024bb2.jsonl, so the session id and run still name the source and the home path is gone. Leave transcript_note as it is, since it then holds."
---

### [BLOCKING] The new corpus case's events are hand-written, and gatefixer's rows answer from them

**Location:** `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/events.jsonl:1`

**Issue:** `case.yaml` marks the events `events_reconstructed: true`.
All three lines were written from the transcript because the run directory was gone, and the StopFailure's `error` value and its field set are guesses.
`PATTERN-test-stand-ins` says what a stand-in answers is "recorded from the real thing, never written by hand", and a test "writes no new content into one".
`docs/research/no-fake-other-modules/shuttle-reed.md:33` says reconstructed lines are "rebuilt by hand, which the rules forbid".
Before this change, those hand-written lines fed only the corpus replay.
Now `loadUsageLimitRecording` feeds them to every usage-limit row of gatefixer's `TestAwait`, replacing the hand-written stand-ins this task deletes.
`newestTurnEnd` and `HoldAtUsageLimit` read the reconstructed StopFailure as the limited turn end.
The board entry asks for a cut of a real recording and says nothing about rebuilding events.
No commit message or change description names the departure.
Real events cannot be recorded on demand, so the way forward is the parent's call.

### [MEDIUM] FailedHoldCountsAsNotHeld no longer distinguishes a failed hold from a held one

**Location:** `internal/gatefixer/await_test.go:131`

**Issue:** The row removes `run.json`, so `HoldAtUsageLimit` fails at `FindRun`.
Under the real engine the limited turn end is a StopFailure.
`TurnEndedAfter` counts only `SessionSignalTurnStart` and `SessionSignalTurnEnd` (`internal/gatefixer/strand.go:139-146`), so the StopFailure never reads as asking, held or not.
`usageLimitWaited` reads the same missing record and returns 0 (`internal/gatefixer/await.go:159-165`).
So a failed hold counted as held also ends on the timeout, and the row passes either way.
The expected reason moved from `DeadReasonAsking` to `DeadReasonTimeout` with no `Loosened-Check:` trailer on either commit of the range.
The change description's claim that "a failed hold … ends the fixer there, where a held one keeps running" does not hold here.
A held fixer whose run record is gone records no wait either.

### [MEDIUM] UsageLimitedTurnEndTheRunnerHoldsIsRunning holds whether or not the runner holds

**Location:** `internal/gatefixer/await_test.go:117`

**Issue:** Under the stand-in, the limit line read as a plain Stop, so an unheld fixer read asking and the row depended on the hold.
Under the real engine, the StopFailure is a `SessionSignalAPIErrorTurnEnd`, which `TurnEndedAfter` never counts.
An unheld fixer therefore also reads running within the 2-second wait.
The row would pass with the hold broken.
`UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout` is the row that depends on the hold, through the wait it records.

### [MEDIUM] The case's source line keeps a path under the home directory

**Location:** `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/case.yaml:3`

**Issue:** The board entry's plan asks that "no prompt text, path under the home directory or account detail stays".
The account directory is replaced by a placeholder, but the project directory `-home-knatte-Code-loomyard-LYMHUB-loom-stop-races` is Claude Code's encoding of `/home/knatte/Code/loomyard-LYMHUB/loom-stop-races`, so the home path and user name stay.
The same file's `transcript_note` says none stays, and the change description repeats that claim.
The transcript and events themselves hold no such path, since `transcript_path` is the bare `transcript.jsonl`, and they hold no prompt text.

## Rejected

- code-scope F1, the scrub step: claudeengine has no transcript scrub; its only scrub, `ScrubbedEnv` in `scrub.go`, lists environment keys. "Through claudeengine's scrub" therefore asks for something the repository lacks, which is a finding against the answer key, not the diff. Its home-path part is kept as F4.
- code-affected-set F3, cross-package testdata: the recording is kept in claudeengine, the one package that reaches Claude, and gatefixer writes no recording of its own. The summary states the reuse as a design decision, and it meets `PATTERN-test-stand-ins`' "kept in the one package that reaches the thing".
- code-affected-set F2, inventory row for `claudeReadingEngine`: its four methods pass each call to the real `Claude`, which the pattern lists as no stand-in. Its embedded `shuttlefake.Engine` is inventoried under the `shuttlefake` row, and the base fixture's identical use is not listed in the gatefixer table either.
- code-correctness NIT on `loadUsageLimitRecording` keying lines by hook: the helper reads one fixed, committed case that holds one line of each hook, and guarding that data against a duplicate it does not hold is defensive code the test does not need.
- code-affected-set F4 is merged into F2.
