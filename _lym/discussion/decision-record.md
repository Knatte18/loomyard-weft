## Goal

```markdown
## Seen (2026-12-01)

`usage-limit-wait` added two stand-ins in `internal/testkit/shuttlefake/usagelimit.go`, `UsageLimitEngine` and `UsageLimitSignalEngine`.
They answer for claudeengine's usage-limit reading, activity reading, session signals and account switch with hand-written answers,
and gatefixer's usage-limit `TestAwait` rows run on them.
claudeengine's corpus holds no recording of a usage-limited turn end, so those rows cannot drive the real engine,
and Code-Review round 2 (finding F14) offered to keep the stand-ins under a Pattern-Departure from `PATTERN-test-stand-ins`.

## Real recordings exist (2026-12-02)

Account 2 hit its five-hour limit at about 13:15 UTC on 2026-12-02, and the agents then running wrote usage-limited turn ends into their transcripts,
such as the session `26af5882-2ed5-45f1-a7c5-1d496f024bb2` of `loom-stop-races` under `~/.claude-account2/projects/`.
The turn end is an assistant line with `"isApiErrorMessage":true` and the text `You've hit your 5-hour limit · resets 6pm (Europe/Oslo)`.
No `tier3` contract test is needed to record one: no test can make an account hit its limit on demand.

## Plan

1. Cut the usage-limited turn end, with the few lines before it the readers need, from one of those transcripts into a claudeengine corpus case,
   scrubbed through claudeengine's scrub so no prompt text, path under the home directory or account detail stays.
   A corpus test reads it through `TurnEndUsageLimited`, `TurnEndActivity` and `usageLimitResetsAt` and checks the limited answer and the 18:00 Oslo reset.
2. Check that gatefixer's tests can build a real `claudeengine.Claude` over that recording,
   with an account file whose fixed row makes `SwitchAccount` answer false.
   If they cannot, the run stops and names what blocks it, rather than keeping the stand-ins under a Pattern-Departure.
3. Drive gatefixer's usage-limit `TestAwait` rows, and the session-signal rows `UsageLimitSignalEngine` serves, through the real engine,
   and delete `internal/testkit/shuttlefake/usagelimit.go`.

## Order

The claude-accounts tasks rework account files, the account switch and the pick in claudeengine,
so this task waits on `account-pick-admission`, the last of them to change `SwitchAccount`.
The orch kept copies of two such transcripts in the prime's `.scratch/usage-limit-recording/`, since the account directories may be cleaned before the run starts.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 1)
  - case-source-keeps-home-path (class scope, severity MEDIUM, open in rounds 1)
  - corpus-events-hand-written-feed-gatefixer-rows (class decision, severity BLOCKING, open in rounds 1)
  - failed-hold-row-no-longer-distinguishes-held (class design, severity MEDIUM, open in rounds 1)
  - running-row-passes-without-the-hold (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
