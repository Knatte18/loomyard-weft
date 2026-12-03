```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and list any goal point that no change builds.

**Decisions** (the decision record has no `Added after Discussion` entries; the Goal's `## Plan` holds three points):
- D1: cut the usage-limited turn end into a claudeengine corpus case, scrubbed through claudeengine's scrub so no prompt text, path under the home directory or account detail stays. A corpus test reads it through `TurnEndUsageLimited`, `TurnEndActivity` and `usageLimitResetsAt` and checks the limit and the 18:00 Oslo reset.
- D2: gatefixer's tests build a real `claudeengine.Claude` over the recording, with a fixed account row so `SwitchAccount` answers false. If they cannot, the run stops.
- D3: drive the usage-limit `TestAwait` rows and the session-signal rows through the real engine, and delete `internal/testkit/shuttlefake/usagelimit.go`.

**Per change:**
- C1, the new corpus case `usage-limit-turn-end` (`case.yaml`, `events.jsonl`, `transcript.jsonl`) → D1.
- C2, the `usage_limit` key in `corpus_test.go` with `checkCorpusUsageLimit` → D1. It reaches `usageLimitResetsAt` through `TurnEndActivity`.
- C3, the corpus paragraph in `claudeengine/doc.go` → forced by C2.
- C4, gatefixer's fixture builds a real engine: `newLimitFixture`, the `SetAccount("A")` pin, `claudeReadingEngine`, `loadUsageLimitRecording`, `runnerClock` → D2 and D3.
- C5, the `TestAwait` row edits: rows switched to the recording, `FailedHoldCountsAsNotHeld` changed, `APIErrorTurnEndSignalOfAUsageLimitIsHeld` removed → D3.
- C6, gatefixer's `TestMain` calls `accountkit.SeedHome` → forced by D2, since `SetAccount` needs a registered, logged-in account A.
- C7, `SeedHome` moved into `accountkit` and battencli's `TestMain` switched to it → forced by C6. It shares a helper that now has two callers rather than copying it; the behaviour is unchanged.
- C8, `usagelimit.go` deleted, with its line in `shuttlefake.go`'s doc and the stand-in row in `docs/research/no-fake-other-modules.md` → D3. The doc edits are forced by the deletion.
- C9, commit `7c0f5daa5`, which rewraps comment lines in files C2–C7 already touch → forced: the comment lint covers the traced changes.

**Per decision:**
- D1 → C1, C2, C3. Only partly built; see F1.
- D2 → C4, C6, C7. Built: the real `SwitchAccount` returns false at `!choice.auto`, because `pinOf` returns the pinned "A" (`accountswitch.go` around line 72, `accountrow.go:34`). The run did not need to stop.
- D3 → C4, C5, C8. Built.

No change goes beyond the scope.

**Findings:**

- **F1. MEDIUM, class `scope`.** Location: `internal/shuttleengine/claudeengine/testdata/corpus/usage-limit-turn-end/case.yaml:3`.
  - D1's scrub step is not built as asked, and a path under the home directory stays in the case.
  - claudeengine has no transcript scrub to run. Its only scrub is `ScrubbedEnv` (`claudeengine/scrub.go:9`), which lists environment keys. So the case was trimmed by hand, and no commit message or change description records the departure.
  - `source.transcript` still holds `-home-knatte-Code-loomyard-LYMHUB-loom-stop-races`, the encoded home-directory path of the source project. Yet `transcript_note` at lines 12–14 of the same file claims "no prompt text, path under the home directory or account detail stays".
  - Fix: drop the home-derived project directory from `source.transcript`, keeping the session id and run, or replace it with a placeholder as the account directory already is. Then make `transcript_note` match the file.

Tool calls:
1. `git show --stat` of `7c0f5daa5` and `44684d9cb`: to map each commit's files to changes. My context had the log messages but not which files each commit touched.

No throwaway repository was created.
