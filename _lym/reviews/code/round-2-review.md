---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: appendUnknown writes no comma while the trimmed object ends in its opening brace, so a condition holding only unknown keys encodes as {"branch":"main"}; storeWithUnknownKeys gains entry d0, and TestStore's UnknownKeysSurviveEdits asserts its key after a save and reload.
  - id: F2
    status: resolved
    answer: grants.yaml gains operator-instructions, a read grant on {lym_config}/heddle.json, and the --layer flag's help says an operator write runs from a host shell. TestGrants checks a subset of the default rows by name and does not disagree with the new row.
  - id: F3
    status: resolved
    answer: TestReplayer's FieldsOnlyTheCommitChangedAreApplied replays a commit that sets when to *.ipynb onto an origin without a condition, and asserts the merged entry keeps the glob with nothing lost.
  - id: F4
    status: resolved
    answer: layerWarnings is a method on *heddleCLI. It warns with the way forward when c.operatorErr is set, and list and get both print it.
  - id: F5
    status: resolved
    answer: Store.Set keeps the stored condition's Unknown map when a patch changes only the glob, and an empty glob still clears the whole condition. TestStore's partial-Set subtest pins both.
  - id: F6
    status: resolved
    answer: The glossary's heddle row names three layers, the operator's heddle.json in the per-user lym config directory among them.
  - id: F7
    status: resolved
    answer: heddleCLI gains lockWait, read through writeLockWait for both the Bolt and the operator lock. The CLI subtest holds the operator lock, sets a 50 ms wait, and asserts the refusal "stayed locked" with the operator file unchanged.
  - id: F8
    status: resolved
    answer: The subtest no longer runs the --when-tracks '[x' refusal; TestStore's ConditionGlobDoesNotParse row holds it.
---

No new finding.
The round is incremental, and no changed hunk holds a BLOCKING defect.

The four focus questions:

- `appendUnknown` and `Condition.MarshalJSON`: a known part that encodes as `{}` is trimmed to `{`, and the first unknown key gets no comma before it, so the result is valid JSON holding every key.
  A known value can never leave the trimmed bytes ending in `{`: an empty-object value ends in `}`, and a string value ends in `"`.
  TestStore's save-and-reload round trip pins entry `d0`.
- `grants.yaml`: an area hub gets a read grant on `{lym_config}/heddle.json`, the same directory `heddleengine.OperatorDir` resolves through `standalonestate.AbsoluteUserConfigDir`.
  The default-grant test checks a subset of the rows by name and agrees with them.
- `entryFields` row for `when`: TestReplayer pins the case where only the commit sets the condition, which is what F3 asked for.
- `layerWarnings` and `Store.Set`: list and get warn when `OperatorDir` returns an error, and a Set that changes only the glob keeps the condition's unknown keys.

`go vet` passes on `internal/heddleengine`, `internal/heddlecli`, `internal/fabricengine`, `internal/shuttleengine` and `cmd/lym`.

## Rejected

- When `AbsoluteUserConfigDir` returns no directory and no error (neither HOME nor XDG_CONFIG_HOME is set, or LOCALAPPDATA on Windows), list and get print no warning, while a `--layer operator` write is refused as "does not resolve".
  This is LOW at most and not BLOCKING, so an incremental round does not raise it.
  F4 asked only for the error case.
- An operator write from a host shell replaces `heddle.json` atomically.
  If the area's path rule is bound to the file's inode, a running area loses read access until its next start.
  This rests on tenter's rule semantics, which are not in this repository and which I could not read.
  It is not BLOCKING either.
- TestReplayer does not pin the reverse case, where the origin holds a condition and the commit leaves it alone.
  That merge is entrymerge's generic per-field rule, which the text field's case already exercises.
