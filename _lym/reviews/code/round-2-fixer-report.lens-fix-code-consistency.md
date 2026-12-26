```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that this round's F1 and F4 changes agree with their surroundings and cover their sets.

Sets left unchecked: none for F1 and F4.

1. **LOW**: `_lym/landing/summary.md`, "Checks". The first sentence now contradicts the added paragraph.
   - It still says `TestSmokeTurnsHookCapture` "was extended with a denied write and run once against a real Claude session".
   - The fix added "was recorded again through the same test and replaced", and ran that test again.

2. **LOW**: F4's correction was made only in `claudeengine/doc.go`; two twins still promise the end at call end.
   - `docs/overview.md:1049`: "so the session stops reading as asking once the call that raised it has ended".
   - `_lym/landing/summary.md`, intro: "The session state now stops reading asking once the call that raised the dialog has ended."
   - Neither holds for a denied or timed-out call that shares its batch with a call still running: its ask stands until `PostToolBatch`.
   - `sessionsignal.go:23` also names "denied or timed out", but it describes when the signal is true of a call, so I don't count it.

3. **LOW**: the corpus case now depends on `call-ends.jsonl`, but two descriptions of what the recording test keeps omit it.
   - `smoke_turns_test.go:636`: "The test keeps the events file, the transcript and the readings in a directory it logs."
   - `docs/research/no-fake-other-modules/shuttle-reed.md:62`: "it keeps the events file, transcript and pane readings".
   - In the same file, the `testdata/corpus/` row (line 88) lists `corpus_test.go` and `signals_test.go` as its readers, and the new `askend_test.go` also reads it.

Tool calls:
- grep for denied/timed-out wording in the shuttle packages and `docs/overview.md`: my context lacked the other sites of F4's claim.
- grep for `hook-capture` and `call-ends` references, with `shuttle-reed.md`: my context lacked that document.
- grep of `sessionsignal.go`, `settings.go`, `shuttleengine/doc.go`, `overview.md` and `hookaskend.go`: my context lacked the full wording of the twin sentences.

I created no throwaway repository.
