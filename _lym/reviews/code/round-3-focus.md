---
round: 3
focus:
  - "internal/shuttleengine/claudeengine/testdata/corpus/hook-capture (events.jsonl and case.yaml): was the case recorded again through TestSmokeTurnsHookCapture, as pattern/PATTERN-test-stand-ins.md asks when a change alters how the engine reads an event? Do case.yaml's source, date, claude_code_version, notes, turn_ends and states describe the recording that is committed, and are ids and paths scrubbed?"
  - "The hook-capture row captured_session_reads_each_source_turn_permission_request_and_end of TestParseSessionSignals in internal/shuttleengine/claudeengine: do its literal expected values match the committed events.jsonl, and which of the ask-end events (PostToolUse, PostToolUseFailure, PostToolBatch) does the recording exercise? Do the recorded fields match what the parsing code reads?"
  - "The Hooks section of internal/shuttleengine/claudeengine/doc.go against RecordAskEnd in askend.go: does the comment state correctly when the ask ends for a call that ran, and for a denied or timed-out call, including one sharing its batch with a call still running?"
  - "The change's summary and commit messages: does what they say about the hook-capture corpus case agree with what the committed diff holds?"
---
