---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: internal/shuttleengine/claudeengine/testdata/corpus/hook-capture/events.jsonl:1
    summary: "The corpus case hook-capture still holds the old recording, though PATTERN-test-stand-ins requires the affected hook kinds to be recorded again in this task and the parent has now given leave for the run."
    fix: "Follow the parent's ruling on F1: \"The run has its parent's leave for one tier3 run of TestSmokeTurnsHookCapture, to record the corpus case hook-capture again, as PATTERN-test-stand-ins asks. First create a directory under the worktree's .scratch and pass its absolute path: LYM_TURN_KEEP_DIR=<path> lym gate test --tier 3 ./internal/shuttlecli -- -run '^TestSmokeTurnsHookCapture$'. Judge the recording by the test's own result; report a package failure caused by a mail daemon still alive at the end, and do not run again for it. Promote the kept files into internal/shuttleengine/claudeengine/testdata/corpus/hook-capture with ids and paths scrubbed as before, update case.yaml and the hook-capture row of TestParseSessionSignals, and correct the sentence in the change's summary that says the case was not replaced. Keep the kept files until the run has landed. If the test itself fails, ask the parent before a second run.\" In case.yaml, update the opening comment, source, date, claude_code_version, the notes with measured times and pids, turn_ends and states from the new run. The test makes its own lym-hook-capture-* directory inside the path you pass, holding events.jsonl, call-ends.jsonl, transcript.jsonl and readings.txt. In signals_test.go, update the row captured_session_reads_each_source_turn_permission_request_and_end from the new events.jsonl, with literal expected values. Unverified: which ask-end lines the new events.jsonl holds, since no kept recording was available to read; .scratch is empty."
    carries: F1
  - id: F4
    severity: MEDIUM
    class: consistency
    location: internal/shuttleengine/claudeengine/doc.go:88
    summary: "The Hooks section still says an ask ends when its call ends even when denied or timed out, but such a call's ask stands until its whole batch ends (the behaviour is in askend.go's RecordAskEnd)."
    fix: "Change only the comment, no code. The parent's ruling on F4 says: \"Accept the gap: the ask of a denied or timed-out call that shares its batch with a call still running stands until the batch ends. No hook marks the end of one denied call, and the gap only makes a session read asking too long, never hides a waiting dialog. Build no second source for the denial. Correct the Hooks section of internal/shuttleengine/claudeengine/doc.go, which says an ask ends when its call ends whether allowed, denied or timed out, so it states this case.\" In doc.go, replace lines 88 to 90 with text that says: the ask of a call that ran ends when the call ends, through `PostToolUse` or `PostToolUseFailure`; a denied or timed-out call reaches neither, so its ask stands until its batch ends, also while another call of the batch still runs; `PostToolBatch` then ends every ask of its agent. Keep the lines on `PreToolUse` and on elicitation dialogs as they are."
    carries: F4
prior:
  - id: F1
    status: open
    answer: "The branch changes nothing under testdata/corpus/hook-capture; case.yaml still reads date 2026-10-11 and Claude Code 2.1.296. The ruling leaves the recording to build."
  - id: F2
    status: resolved
    answer: "askEndRows now runs the binary lymbin.Build returns, through a wrapper that records the arguments and passes the call on. The test no longer calls RecordAskEnd itself."
  - id: F3
    status: resolved
    answer: "Elicitation dialogs carry elicitationCall and elicitation_response ends that ask, with rows in TestParseSessionSignals and TestSessionFold."
  - id: F4
    status: open
    answer: "The ruling accepts the gap and leaves only the correction of claudeengine/doc.go, which still holds the wrong sentence."
  - id: F5
    status: resolved
    answer: "applyTranscriptMarkers drops every ask not newer than the interrupt, and two TestSessionFold rows cover a later fork ask and its end."
  - id: F6
    status: resolved
    answer: "An idle notice right after an ask end in a running turn reads unknown with a contradiction, except in an interrupted turn."
  - id: F7
    status: resolved
    answer: "shuttleengine/doc.go now says the session then reads as a running turn, or as the turn end the first ask came after, which is what applySignal does."
---

Five of the seven earlier findings are fixed.
The other two wait on work the parent's rulings ask for and the branch does not hold yet.
I found no new blocking defect in the changed hunks.

I ran the tests of `internal/shuttleengine/claudeengine`, `internal/shuttleengine` and `internal/shuttlecli` that cover this change with `lym gate test --tier 1`, and they passed.
I did not run the `tier3` test: the ruling gives leave for one run, which belongs to the fixer.

### [BLOCKING] The hook recording is still the old one

**Location:** `internal/shuttleengine/claudeengine/testdata/corpus/hook-capture/events.jsonl:1`

**Issue:** `pattern/PATTERN-test-stand-ins.md` says a change to how an engine "reads an event" "records the affected kinds again through those tests in the same task".
The diff reads new fields of `PermissionRequest` and reads `PostToolUse`, `PostToolUseFailure` and `PostToolBatch` as ends of asks.
The recording holds one permission request, no denied one and no ask end.
The row in `TestParseSessionSignals` therefore reads a recorded ask but no recorded end of one.
The ruling settles that the case is recorded again, and gives leave for the run.

### [MEDIUM] The Hooks section misstates when a denied call's ask ends

**Location:** `internal/shuttleengine/claudeengine/doc.go:88`

**Issue:** The section says "An ask ends when its call ends, whether the call was allowed, denied or timed out."
`RecordAskEnd` ends one call's ask only on `PostToolUse` and `PostToolUseFailure`.
A denied call reaches neither, so its ask stands until `PostToolBatch`, which waits for every call of the batch.
The ruling accepts that behaviour and asks for this text to state it.

## Focus answers

- **Recording:** not covered, and the ruling asks for a new recording. See F1.
- **Ask-end test:** it drives the real verb through to the written record.
  The state each step asserts is read from the events file, and no other code in the test writes an ask end there.
  The fixer's report says the row failed with the verb broken.
  I did not break the hook command myself, but the row checks at each step whether the verb started and with which arguments.
- **Elicitation dialogs:** an elicitation beside another open ask opens an ask of its own.
  When the other call ends first, the session still reads asking, and it stops when the elicitation is answered.
  This holds for the main agent and for a fork when both notifications name the same agent.
  With no `agent_id` on either line, both count as the main agent's, so they still match each other.
  No captured notification shows which of the two Claude writes.
  A main-agent `PostToolBatch` also ends an elicitation ask kept under the main agent.
- **Ask lifetime:** a denied call beside a long call reads asking until the batch ends, which the ruling accepts.
  After an interrupt, a fork's ask reads asking and its end reads as the interrupt stall again.
  An idle notice right after an ask end in a running turn reads as a contradiction.
- **Docs against behaviour:** `shuttleengine/doc.go` matches the fold.
  `claudeengine/doc.go` does not, for a denied or timed-out call. See F4.
