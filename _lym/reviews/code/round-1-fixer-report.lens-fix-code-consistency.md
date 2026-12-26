```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings and covers each finding's set.

Sets left unchecked: none (F2, F3, F5, F6 and F7 searched).

**LOW: the change description was not updated for F3** (`_lym/landing/summary.md`, "Design decisions" and "What changes")
- The text still says: "A notification that names no call counts as a second notice of an ask that is already open. When it stands alone, it ends with its agent's batch."
- An elicitation notification names no tool call, but it now opens an ask of its own (`notificationSignals` in `claudeengine/signals.go`), even beside another open ask.
- "What changes" names only `PostToolUse`, `PostToolUseFailure` and `PostToolBatch` as ends of asks. It omits `elicitation_response`.
- The description also says nothing about the F5 change (an interrupt ends the asks before it) or the F6 change (an idle notice after an ask end reads as a contradiction).

I found no other disagreement: no code or test still uses the removed `derivedIsAskReleasedBy` or `notificationSignalKinds`, and `dialog.go`, the only other reader of ask signals I found, ignores `Call`.

Calls made (all reads; no throwaway repository created):
- grep of docs and code for the interrupt, idle-notice and elicitation wording: my context only had searches of a few files.
- grep for sibling tests of the verb and other producers of ask signals: not in my context.
- `sed` of `dialog.go` with a grep for `.Call` readers: I had not seen that consumer.
- `cat _lym/landing/summary.md`: the change description was not in my context.
