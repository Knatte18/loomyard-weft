```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or documents it, and checked whether the diff left any of it wrong.

**Affected set per change**

- **`internal/testkit/shuttlefake/usagelimit.go` deleted** (`UsageLimitEngine`, `UsageLimitSignalEngine`, `UsageLimitLine`, `TurnStartLine`)
  - Callers: `gatefixer/await_test.go` and `fixture_test.go`. Covered, both rewritten.
  - Kit doc `shuttlefake.go`: covered, the line naming the two engines is gone.
  - Inventory `docs/research/no-fake-other-modules.md` row: covered.
  - Per-area inventory `shuttle-reed.md` and the `## gatefixer` section of `webster-shed.md`: neither named the usage-limit engines, so nothing was left stale.
  - A grep of code, docs and yaml finds no remaining reference.
- **New `claudeReadingEngine` in `gatefixer/fixture_test.go`** (embeds `shuttlefake.Engine` and sends four calls to the real `claudeengine`)
  - The `## gatefixer` table in `webster-shed.md` (lines 124-131) lists every stand-in in `fixture_test.go` but not this type. Not covered (F2).
- **New corpus case `usage-limit-turn-end`, with `events_reconstructed: true`**
  - Readers: `corpus_test.go` replay, and now gatefixer's `loadUsageLimitRecording`.
  - Rule docs: `PATTERN-test-stand-ins.md` says what a stand-in answers is "recorded from the real thing, never written by hand". The inventory `shuttle-reed.md:33` says reconstructed events lines "rebuilt by hand, which the rules forbid".
  - Not covered (F1).
- **gatefixer reads claudeengine's `testdata` by relative path**
  - Rule doc: `PATTERN-test-stand-ins` says a recording is "shared through a kit under `internal/testkit/&lt;kit&gt;/` or kept in the one package that reaches the thing". Not covered (F3).
- **New `case.yaml` key `usage_limit`** (`corpusCase.UsageLimit`, `corpusUsageLimit`)
  - Reader: `replayCorpusCase` → `checkCorpusUsageLimit`.
  - Doc: `claudeengine/doc.go` corpus paragraph, updated. Covered.
  - Other cases leave the key out, so it reads nil. Covered.
- **`accountkit.SeedHome` added; battencli's `seedAccountHome` removed**
  - Callers: battencli `TestMain` and gatefixer `TestMain`. Covered.
  - `loomcli/smoke_helpers_test.go:72` still calls `SeedLoggedInAccount` on its own home. That is a valid separate use, unchanged.
  - battencli still uses `lymtemp` (`Remove`, line 63), so the import stays valid.
  - The `accountkit` package doc is updated. Covered.
- **`TestAwait` row `FailedHoldCountsAsNotHeld`: `wantReason` changed from asking to timeout; row `APIErrorTurnEndSignalOfAUsageLimitIsHeld` removed**
  - Commit messages: neither commit in the range carries a `Loosened-Check:` trailer. Not covered (F4).
  - The removed row's assertion is still held, at the same strength, by `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout` on the same engine. Not a removal.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **`Pattern-Departure:` and `Root-Cause:` trailers:** none in the range, and none is needed.

**Findings**

- **F1.** MEDIUM, design. Location: `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/events.jsonl` (lines 1-3), as read by `internal/gatefixer/fixture_test.go` `loadUsageLimitRecording`.
  - Summary: the gatefixer rows that replaced the hand-written stand-ins now take their turn-end, turn-start and limited lines from events that were rebuilt by hand.
  - Evidence: `case.yaml` sets `events_reconstructed: true`, and its `events_note` says "rebuilt from the transcript". `PATTERN-test-stand-ins.md` says "What it answers is recorded from the real thing, never written by hand". `docs/research/no-fake-other-modules/shuttle-reed.md:33` says reconstructed lines are "rebuilt by hand, which the rules forbid".
  - The StopFailure's `error` value and the field set of the UserPromptSubmit are guesses, not recordings.
  - Neither the commit messages nor the change description name this departure from the rule.
- **F2.** LOW, consistency. Location: `docs/research/no-fake-other-modules/webster-shed.md:124-131` (`## gatefixer` table).
  - Summary: the new `claudeReadingEngine` in `internal/gatefixer/fixture_test.go` is not in the gatefixer stand-in inventory.
  - Evidence: that table lists every other fake in `fixture_test.go`. `claudeReadingEngine` embeds `shuttlefake.Engine` for launches, and only its four reading and switch methods go to the real engine.
- **F3.** LOW, design. Location: `internal/gatefixer/fixture_test.go`, `usageLimitCaseDir`.
  - Summary: gatefixer reaches into another package's `testdata` by the relative path `../shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end` to share the recording.
  - Evidence: `PATTERN-test-stand-ins.md` says each outside thing's stand-in is "shared through a kit under `internal/testkit/&lt;kit&gt;/` or kept in the one package that reaches the thing". gatefixer is not the package that reaches Claude, and no kit carries the recording.
- **F4.** MEDIUM, consistency. Location: `internal/gatefixer/await_test.go`, row `FailedHoldCountsAsNotHeld`; commit `44684d9cb`.
  - Summary: the row's expected reason changed from `DeadReasonAsking` to `DeadReasonTimeout` with no `Loosened-Check:` trailer on any commit of the range.
  - Evidence: `git log` of the range. The commit body explains the change in prose ("FailedHoldCountsAsNotHeld now ends on the timeout") but carries no trailer and no measured cause.
  - With the real engine, a timeout follows whether or not the failed hold counts as held, because the run record is removed, so the row now admits the failure its name rules out.

Tool calls:
1. Grepped the per-area inventory for usage-limit mentions, the callers of `accountkit`, and the gatefixer and shuttlefake docs: the manifest did not cover the callers of the changed testkit symbols or those docs.
2. Grepped the per-area inventory for gatefixer and shuttlefake rows, and read battencli's testmain imports: needed to find which inventory sections cover the changed fixtures, and whether the `lymtemp` import is still used.
3. Read the `## gatefixer` section of `webster-shed.md` and the `shuttlefake` section of `shuttle-reed.md`: needed the full inventory rows the change affects.
4. Read the recordings part of `shuttle-reed.md` and grepped `PATTERN-test-isolation.md`: needed the inventory's verdict on reconstructed corpus events.

I created no throwaway repository.
