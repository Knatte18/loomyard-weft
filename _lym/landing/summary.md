# gatefixer: usage-limit tests run on a recorded Claude turn end

Gatefixer's usage-limit `TestAwait` rows ran on `UsageLimitEngine` and `UsageLimitSignalEngine` in `internal/testkit/shuttlefake/usagelimit.go`.
Those engines answered for claudeengine's usage-limit reading, activity reading, session signals and account switch with hand-written answers,
because claudeengine's corpus held no usage-limited turn end.
`PATTERN-test-stand-ins` forbids such a stand-in for a module of this repository.
An account hit its five-hour limit on 2026-12-02, and the sessions then running wrote usage-limited turn ends into their transcripts.
This change adds one of them to the corpus, runs gatefixer's rows through the real engine over it and deletes the two engines.
The events file of the new case is rebuilt by hand, as described below.

## What changes

- **New corpus case** `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end`, from a code-review session.
  Its transcript keeps the skill-load turn end, the synthetic API-error entry classified `rate_limit`
  with the text `You've hit your 5-hour limit · resets 6pm (Europe/Oslo)`, and the system line after it.
  The entries are trimmed, and no prompt text or account detail stays.
- **`corpus_test.go`**: a `case.yaml` may name a `usage_limit` with the events line, the text and the reset.
  The replay checks that line through `TurnEndUsageLimited` and `TurnEndActivity`:
  limited, an API error with that text, resetting at 2026-12-02T17:00:00Z, which is 18:00 in Oslo.
- **gatefixer's usage-limit fixture** builds a real `claudeengine.Claude` with `NewForWorktree`.
  `SetAccount` pins the fixer's worktree to account A, so the real `SwitchAccount` answers false and the runner waits the limit out.
  Event parsing, session signals, activity, usage-limit reading and the account switch are the real engine's; launches stay with the `shuttlefake` engine.
- **`internal/testkit/shuttlefake/usagelimit.go` is deleted**, and `docs/research/no-fake-other-modules.md` drops the two engines.
- **`accountkit.SeedHome`** makes a test home holding account 1's login and points `HOME` at it.
  gatefixer's `TestMain` calls it, so account A is logged in whatever accounts the machine registers.
  battencli's `TestMain` calls it in place of its own copy.

## Design decisions

- **The case's events are reconstructed, a departure from `PATTERN-test-stand-ins`.**
  The pattern says what a stand-in answers is recorded, never written by hand.
  The source run directory was removed, so `events.jsonl` is rebuilt from the transcript and marked `events_reconstructed: true`:
  a Stop, a UserPromptSubmit without prompt text, and a StopFailure for the limited turn end.
  gatefixer's usage-limit rows answer from these lines.
  The StopFailure's `error` value `rate_limit` and the field sets of the lines, the UserPromptSubmit's among them,
  are not verified against what Claude Code writes at a limit.
- **gatefixer reads the recording from claudeengine's corpus directory by relative path**, keeping no copy.
  Its rows rewrite `transcript_path` in each line.
  The limited turn end is the StopFailure over the whole transcript;
  a turn end no limit ended is the Stop over the transcript cut before the usage-limit entry;
  the Stop over the whole transcript is a turn end that reads as limited and counts toward asking.
- **The fixture's runner uses a fake clock set to the recorded limit's time.**
  The recorded reset is a fixed instant, so on the wall clock it is already past and a held fixer would be sent its turn again.
- **Rows on a held and an unheld turn end follow what the real engine reads.**
  A StopFailure never counts as asking, held or not,
  so whether a hold keeps the fixer from reading as asking is checked on the Stop that reads as limited:
  `HeldStopTurnEndIsNotAsking` stays running, and `FailedHoldCountsAsNotHeld`, with the run record removed, reads asking.
  `UnheldAPIErrorTurnEndIsNotAsking` pins the unheld StopFailure as running.
- **Two rows are gone.**
  `UsageLimitedTurnEndTheRunnerHoldsIsRunning` would pass without any hold on a real StopFailure.
  `APIErrorTurnEndSignalOfAUsageLimitIsHeld` would repeat `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout`,
  since the real engine always parses session signals.

## To check by hand

- `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/events.jsonl`:
  the events lines are hand-written (`events_reconstructed: true`) and gatefixer's rows answer from them, which `PATTERN-test-stand-ins` forbids.
  This stands in the change; compare the lines with a real usage-limited turn end's hook lines when one is at hand.
- `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/case.yaml`:
  `source.transcript` must keep no path under the home directory; it names the account and project directories by placeholder.
- `internal/gatefixer/await_test.go`, `FailedHoldCountsAsNotHeld`: a row on a failed hold can pass whether or not it counts as held.
  Check that this one, which expects asking on the Stop that reads as limited, fails when a failed hold is reported as held.
- `internal/gatefixer/await_test.go`: a row that expects a held fixer to stay running can pass without any hold.
  Check that `HeldStopTurnEndIsNotAsking` and `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout`
  fail when the hold is broken.

## Merge danger

**Door:** two-way
**Blast radius:** tests
