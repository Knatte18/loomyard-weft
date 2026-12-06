# Log every Claude web search and fetch beside the hub's event record

Every web search and page fetch an agent makes is now logged with the query or URL, the session that made it and the task it serves.
The log is a new JSON-lines file beside the hub's event record in Bolt.
A before-tool hook writes it in the background, so logging costs no tokens and never holds up or refuses a call.

## What changes

- **A web log beside the event record.**
  `hubevents` gains `_lym/events/web-log.jsonl` (`lymdirs.HubWebLogFileName`), one line per lookup in the event line's form:
  kind `web-search` or `web-fetch`, `what` the query or URL, `actor` the asking strand, `slug` the strand's task,
  and a new optional `session` key holding Claude Code's session id.
  `Recorder.AppendWeb` appends under the board's write lock, prunes by `report.event_retention_days` and commits the web log alone.
  It renders no `digest.md`, so `ReadSpan`, the digest and `lym report digest` see no web traffic.
  `Replayer` now also claims the web log and merges a diverged commit of it by line id, as it does the event record.
  `Recorder.write` and `Replayer.Apply` now take the file they work on;
  the event record's behaviour is unchanged.
- **The hook.**
  Every Claude settings document, a run's and an opened session's, carries a `PreToolUse` entry matching `WebSearch|WebFetch`.
  It runs `lym shuttle hook-web claude` from `$CLAUDE_PROJECT_DIR` with `async: true` and its output discarded.
  `hookCommand` gains the `async` field for this.
- **The verb.**
  The hidden `lym shuttle hook-web <engine>` has the engine parse the hook input through a new optional capability,
  `shuttleengine.WebLookupParser`, which `shuttleengines.WebLookupParser` looks up by engine name.
  It then resolves the hub from the working directory with `lymcwd.ResolveWithin` and appends through the new `boardengine.RecordWebLookups`.
  The strand comes from `LYM_STRAND_NAME` and the task from `agentname.TaskSlug`.
  A session with no strand logs `operator`.
  The verb prints nothing on success, reports a failure on standard error, and always exits 0.
- **Claude's parser.**
  `Claude.WebLookup` reads `tool_input.query` for WebSearch, `tool_input.url` for WebFetch, and `session_id`.
  A call of any other tool logs nothing.
- **Docs.**
  The package docs of `hubevents`, `claudeengine` and `shuttleengines` describe the web log and the hook,
  and so do `docs/overview.md`, `PATTERN.md`'s `PATTERN-hub-events` entry, its background, and `PATTERN-sole-parsers`.
  The area access study's preamble and its index entry record question 4 as acted on.

## Design decisions

- **Beside the record, not in it.**
  Web lines go to their own file, which reuses the event record's line form, lock, retention and replay.
  That keeps the operator's digest and every reader of the event record free of web traffic,
  and it needs no change to the importance mark.
- **A log, never a barrier.**
  The hook is `async`, so a slow board lock or a failed commit never delays the tool call, and the hook cannot deny it.
  The command ends in `; true` and discards its output.
- **Fields read from a summary.**
  Claude Code's hooks page was read only through a summary for the `query` and `url` fields.
  Its common fields (`session_id`), the `async` key and the matcher rule were read verbatim:
  a matcher of letters and `|` is a list of exact tool names.
  So that a field under another name still leaves a trace,
  `WebLookup` logs the whole tool input as compact JSON when the expected field is missing or empty.
- **The run comes from the strand name.**
  The task is the strand name's slug, so a session of the prime, such as the orchestrator, logs no slug, and its actor names it.
- **Claude only.**
  Codex sessions carry no web hook. The capability is optional, so an engine without it logs nothing,
  and no launch manifest item was added, so engine parity compares nothing new.

## Tests

- `hubevents`: `TestRecorderAppends` gains a row in which a web line lands in the web log with its session, and the event record and digest stay untouched.
  `TestReplayerMergesByLineID` now also merges a diverged web log commit and checks that the replayer claims the file.
  `TestEventJSONKeepsUnknownKeys` pins the `session` key.
- `claudeengine`: `TestWebLookup` covers a search, a fetch, a fetch without `url`, another tool and input that is not JSON.
  `TestWebLookupHook_RidesEverySettingsDocument` pins the one async entry in a run's document and an opened session's.
  The deny matrix's PreToolUse count and the opened document's hook keys move by that one entry.
- `shuttlecli`: `TestHookWebVerb_LogsEachWebLookupInTheHubsWebLog` runs the verb over a real hub, from the prime worktree and from outside any worktree.

## Merge danger

**Door:** one-way
**Blast radius:** hubevents
