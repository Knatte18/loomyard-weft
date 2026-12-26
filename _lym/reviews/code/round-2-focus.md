---
round: 2
focus:
  - "PATTERN-test-stand-ins, recording: the diff changes how the Claude engine reads hook events (PermissionRequest fields; PostToolUse, PostToolUseFailure and PostToolBatch as ends of asks). Do the corpus case under internal/shuttleengine/claudeengine/testdata/corpus/hook-capture, its case.yaml source lines and TestParseSessionSignals cover the affected kinds as the entry requires, or does a ruling in the record settle it?"
  - "PATTERN-test-stand-ins, ask-end test: in internal/shuttleengine/claudeengine/hookcmd_integration_test.go (askEndRows), does the test drive the repository's real hook-ask-end verb (internal/shuttlecli/hookaskend.go) through to a written record, and does it fail when the hook command or the verb is broken?"
  - "Elicitation dialogs: in internal/shuttleengine/claudeengine/signals.go and OpenAsks.Apply, what does the session read when an elicitation dialog opens beside another open ask, when that other call ends first, and when the elicitation is answered, for the main agent and for a background fork?"
  - "Ask lifetime: in internal/shuttleengine/sessionstate.go, openasks.go and internal/shuttleengine/claudeengine/askend.go, what does the session read after a denied or timed-out call that shares a batch with a long call, after an interrupt followed by a fork's ask and its end, and after an idle notice that follows an ask end in the same turn?"
  - "Docs against behaviour: do the statements about asks in internal/shuttleengine/doc.go and internal/shuttleengine/claudeengine/doc.go match what the fold does, both for when an ask ends and for which state the session reads once all asks have ended?"
---
