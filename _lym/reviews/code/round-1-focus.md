---
round: 1
focus:
  - "OpenAsks pairing (internal/shuttleengine/openasks.go, claudeengine/signals.go): for each ask source (PermissionRequest, AskUserQuestion PreToolUse, Notification kinds that map to an ask, elicitation dialogs, a fork's dialog), in each arrival order, which signal ends it? Check a notice that carries no tool name or agent id, two signals raised by one call, and whether an ask can stay open or be ended early."
  - "Call identity (claudeengine/askend.go callIdentity): does tool_name plus tool_input match between the request payload and the call-end payload for every asking tool, including when an answer or a hook changes the input? Where it does not match, when does the session stop reading asking, and does that meet the record's Idea?"
  - "Concurrent writes to the events file (appendAskEnd against the recording hooks' separate stamp, payload and newline writes, and against other ask-end processes): check every point the appended record can land, and how the parser then attributes stamps and payloads."
  - "Ask marker lifecycle (askRecordingCommand, askEndHookStep, clearAskMarker): check the races between parallel hooks, what happens after asks end by turn start, turn end, interrupt or session end with no call end, and the per-call cost while the marker stands."
  - "SessionFold on SessionSignalAskEnd (internal/shuttleengine/sessionstate.go): is the restored state right after a turn end, idle notice, interrupt release, compaction or an incremental Fold across calls? Check how the new kind affects the newest-signal bookkeeping and every other consumer of signals or events-file lines."
  - "Tests: do the new and changed tests (hookcmd_integration_test.go, sessionstate_test.go, smoke_turns_test.go, settings_test.go) exercise what their comments claim, including a denied or timed-out call, and do any rest on hook behavior that no captured payload shows?"
---

Seed focus for round 1, taken from the decision record's Seen, Cause and Idea sections and the committed diff. No finding is asserted here.
