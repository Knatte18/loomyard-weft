# End the asking state when the call that asked ends

A Claude session read as asking from a permission dialog until its turn ended, also while the agent worked on.
A sender or a watcher then took a working agent for one that waits on a person.
The session now stops reading as asking once every open ask has ended.

## What changes

- `PostToolUse`, `PostToolUseFailure` and `PostToolBatch` record the end of an ask through the hidden verb
  `lym shuttle hook-ask-end`.
  The hooks that can raise an ask touch an `open-ask` marker in the run directory,
  and with no marker the end-of-call hooks start no `lym shuttle hook-ask-end` run.
- The session state tracks each open ask by agent and call (`OpenAsks`).
  Once none is left, it reads as a running turn again, or as the turn end that the first ask came after.
- An elicitation dialog is an ask of its own, which the `elicitation_response` notification ends.
- An interrupt ends every ask that is not newer than it.
- An idle notice right after an ask's end, in a turn that was not interrupted, reads unknown with a contradiction.

## Design decisions

- A call is identified by a hash of its tool name and input.
- No ask ends on `PreToolUse`: another call of the same batch can start while the dialog still stands.
- A denied or timed-out call reaches neither `PostToolUse` nor `PostToolUseFailure`,
  so its ask ends only with `PostToolBatch`.
  No second source is built for a denial:
  the delay makes a session read as asking too long, and never hides a waiting dialog.
- `AskEndRecorder` is an optional engine capability.
  Codex does not implement it, so its sessions behave as before.

## To check by hand

- The ask of a denied or timed-out call stands while another call of the same batch still runs,
  so the session reads as asking although that dialog is gone
  (`RecordAskEnd` in `internal/shuttleengine/claudeengine/askend.go`).
- No live session has been observed running the new verb from its hooks.
  The `hook-capture` corpus was recorded with a `lym` that lacked `hook-ask-end`,
  so its events file holds no ask end.
  Its `call-ends.jsonl` holds the raw hook inputs, which the tests pass to `RecordAskEnd`.
  With the new binary installed, deny or approve a permission dialog in a Claude run
  and check that the session stops reading as asking while the turn goes on.
- No recording shows an elicitation notification, so how Claude Code writes one is covered by constructed input only.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
