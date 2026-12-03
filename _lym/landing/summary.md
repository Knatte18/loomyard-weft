# gatefixer's usage-limit tests run on a recorded real Claude turn end

Gatefixer's usage-limit `TestAwait` rows ran on `UsageLimitEngine` and `UsageLimitSignalEngine` in `internal/testkit/shuttlefake/usagelimit.go`.
Those two engines answered for claudeengine's usage-limit reading, activity reading, session signals and account switch with hand-written answers,
because claudeengine's corpus held no recording of a usage-limited turn end.
Such a stand-in for another module of this repository is what `PATTERN-test-stand-ins` forbids.
A real account hit its five-hour limit on 2026-12-02, and the sessions then running wrote usage-limited turn ends into their transcripts.
This change adds one of them to the corpus, runs gatefixer's rows through the real engine over it, and deletes the stand-ins.

## What changes

- **New corpus case** `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end`.
  It is cut from a review session whose turn the limit ended.
  - The transcript keeps the skill-load turn end, the synthetic API-error entry classified `rate_limit` with the text `You've hit your 5-hour limit · resets 6pm (Europe/Oslo)`, and the system line after it.
    Each entry keeps only the fields the transcript readers take, and no prompt text, path under the home directory or account detail stays.
  - The run directory was removed, so `events.jsonl` is rebuilt from the transcript, as for `fork-killed-api-error`: a Stop, a UserPromptSubmit with no prompt text and the StopFailure of the limited turn end.
- **`corpus_test.go`**: a case.yaml may name a `usage_limit` with the events line, the text and the reset.
  The replay reads that line through `TurnEndUsageLimited` and `TurnEndActivity`, so the limit must read as limited, as an API error with that text, and as resetting at 2026-12-02T17:00:00Z, 18:00 in Oslo.
- **gatefixer's usage-limit fixture** now builds a real `claudeengine.Claude` with `NewForWorktree`.
  It pins the fixer's worktree to account A with `SetAccount`, which writes the account file's fixed row, so the real `SwitchAccount` answers false and the runner waits the limit out.
  Session signals, activity, usage-limit reading and the account switch go to the real engine.
  Launches stay with the shuttlefake engine, as in the corpus replay.
  The rows append the case's recorded lines.
  - The limited turn end is the StopFailure, naming the whole transcript.
  - A turn end no limit ended is the Stop, naming the transcript cut before the usage-limit entry.
  - A turn start is the UserPromptSubmit.
- **`internal/testkit/shuttlefake/usagelimit.go` is deleted**, and the stand-in inventory in `docs/research/no-fake-other-modules.md` no longer lists it.
- **`accountkit.SeedHome`** makes a test home holding account 1's login and points HOME at it.
  gatefixer's `TestMain` calls it so `SetAccount` finds a registered, logged-in account A on any machine.
  battencli's `TestMain` now calls it too, in place of its own copy.

## Design decisions

- **The usage-limit fixture's runner runs on a fake clock at the recorded limit's time.**
  The recorded reset, 17:00 UTC on 2026-12-02, is fixed and already past on the wall clock.
  A runner on the wall clock would therefore send the turn again on a row's second poll, and wait out the send's real confirmation timeout.
  At the recorded time the reset lies ahead, so a held fixer stays held, and no row reads the wall clock.
- **`FailedHoldCountsAsNotHeld` now expects the timeout instead of asking.**
  Claude Code ends a usage-limited turn with a StopFailure, which is an API-error turn end, and Await never reads that as asking.
  The stand-in had read its limit line as a plain Stop.
  The row now moves the clock past the timeout, so a failed hold, which records no wait, ends the fixer there, where a held one keeps running.
- **`APIErrorTurnEndSignalOfAUsageLimitIsHeld` is gone.**
  The stand-ins split the engine into one with session signals and one without.
  The real engine always has them, so that row became the same case as `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout`.
- **gatefixer's test reads the recording from claudeengine's corpus directory by relative path**, rather than keeping a copy of it.
  The corpus test already runs claudeengine's readers over the recording, so the readers and gatefixer's rows always work from the same bytes.

## Merge danger

**Door:** two-way
**Blast radius:** tests
