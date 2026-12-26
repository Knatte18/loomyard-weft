```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fixer changed for F2, F3, F5, F6 and F7.

**LOW: `sessionstate.go`, the F6 `idleInTurn` condition. A one-pass reader can read an interrupted dialog as unknown/contradiction instead of as an interrupt stall.**
- **Input:** `turnStart, ask(call), askEnd(call), idleNotice`, folded in one `Fold` with `Interrupted=true`.
- **Trace:** the ask end leaves a running turn, so the idle notice now sets unknown/contradiction. `applyTranscriptMarkers` then sees neither a running turn nor an asking state, so the interrupt is never applied. Before the change the same input read idle-stalled/interrupt.
- **Limits:** a wait loop that applied the marker at an earlier poll is unaffected. `turnStart, idleNotice` with `Interrupted=true` already reads as contradiction, so this matches existing behaviour for interrupted turns. It also needs Claude Code to record a call or batch end and then an idle notice after an interrupt, which I have not verified.

I found no other defect, from tracing the code already in context:
- **F3:** elicitation asks and ends match on agent and call, and `permission_prompt` still has no call. A response with no open ask changes nothing. The ask marker it leaves is cleared by the next call's end.
- **F5:** removing `derivedIsAskReleasedBy` keeps the zero-time behaviour. An ask newer than the marker stays open.
- **F2:** the wrapper passes standard input to the real verb, and the row failed with the verb broken.
- **Tests:** the parser and interrupt rows failed with their fixes removed. The fold row for a dialog beside a call's ask tests generic `Apply` behaviour, so the parser rows are what guard F3.

Tool calls: none. I created no throwaway repository.
