```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens, tracing each changed function on concrete inputs.

**Per function or branch: the case I ran, and the result**

- `Recorder.Append`, through `appendLogged(eventRecordFile)`: one draft on a seeded record writes the record, renders `digest.md` and commits `[FileRel, DigestFileRel]`. This matches the old behaviour. Correct.
- `Recorder.AppendWeb` with no drafts returns nil before any lock. Correct.
- `Recorder.AppendWeb` with a missing Bolt directory: `appendLocking` fails the `os.Stat` and the warning is logged with `file`. Correct.
- `Recorder.AppendWeb` on a hub with no web log yet: `readLines` returns nil for a file that does not exist (`event.go:318`), and `appendToFile` runs `MkdirAll` and creates the file (`record.go:246`). Only `[WebLogFileRel]` is committed and no digest is written. Correct.
- `Recorder.write`, web log with one line past the retention bound plus slack: `prune` keeps the recent lines, the file is rewritten whole with `AtomicWriteBytes`, and `committed` holds the web log alone. Correct.
- `Recorder.AppendHeld` still writes `eventRecordFile`. Correct.
- `Recorder.commit(paths)` with `SkipGit` true returns before anything. A failed commit is logged with `paths`, and the pusher starts. Correct.
- `Replayer.Claims`: the record, the web log and `digest.md` return true; `board.json` returns false. Correct.
- `Replayer.Apply`, commit that touches only the web log:
  - Record pass: parent and commit are nil and `parentIDs` is empty, so no origin line drops and nothing is added. `changed` is false, so the record and digest are left alone.
  - Web pass: the merge runs.
  - `Empty` is false. Correct.
- `Replayer.Apply`, commit that touches only the record: the web pass has nil parent and commit, finds the origin web log present or absent, and leaves `changed` false. The digest is rendered from the merged record. Correct, and identical to before.
- `Replayer.Apply` where origin already holds everything: both passes are unchanged, so `Empty` is true and nothing is written. Correct.
- `Replayer.Apply` where the web log write fails after the record is written: an error is returned after a partial write. The caller `runByEntryApply` (`replay.go:733-736`) already treats a failure from one replayer after another has applied the same way, so this partial state is the shape the caller already expects. Not a defect.
- `mergeByLineID` with a line the commit pruned that origin still holds: dropped, `changed` true. A line added locally that origin lacks: appended. A line both hold: kept once. Undecoded lines from origin are kept. The result is sorted only when `changed`. Correct.
- `hookWebCmd` RunE: every error goes to stderr and RunE returns nil, so the exit code is 0. `ShouldAbort` returns nil. Correct.
- `hookWeb` with engine `"codex"`: there is no parser, so an error is printed and the exit is 0. Correct.
- `hookWeb` with stdin that is not JSON: `WebLookup` returns an error, which is printed with exit 0. Correct.
- `hookWeb` with a `Bash` tool call: `isWeb` is false and the error is nil, so it returns nil and writes nothing. Correct.
- `hookWeb` run outside a worktree: `ResolveWithin` fails, the error is printed, exit 0. Correct.
- `hookWeb` where `RecordWebLookups` fails, for example the board lock wait runs out: the error is printed, exit 0, and the hook command sends it to `/dev/null`. The `logger.Warn` in `appendLogged` keeps a trace. Correct; the pattern says a failed write never fails its verb.
- `webLookupDraft`:
  - strand `""`: actor `operator`, slug `""` because `TaskSlug` of an unparseable name returns `""` (`agentname.go:306`).
  - strand `ly:alpha:darn`: slug `alpha`.
  - `Fetch` true gives the kind `web-fetch`.
  - Correct.
- `Claude.WebLookup`:
  - WebSearch with a query: the target is the query. Correct.
  - WebFetch with a URL: the target is the URL. Correct.
  - WebFetch whose input carries `uri` instead of `url`: the target is the compact JSON of the whole input. Correct.
  - WebSearch whose `query` is an array: the type error is ignored, the query is empty, and the target falls back to the compact input. Correct.
  - WebSearch with `tool_input` absent or null: the target is empty. Finding 1 below.
- `compactJSON`: well-formed input is compacted. Input that does not compact, including nil, is returned raw. Correct as its comment states.
- `webLookupHookCommand`: the subshell inherits stdin, so lym reads the hook input. A failed `cd` falls through and runs from the current directory. Output is discarded and `; true` forces exit 0. Correct.
- `buildSettings`: the web hook entry is appended unconditionally after the denies, so a run with every deny off still has `PreToolUse` and the `omitempty` key stays present. Correct.
- `buildOpenSettings`: `PreToolUse` holds the web entry. Correct.
- `shuttleengines.WebLookupParser`: an unknown name returns false, and an engine without the capability fails the type assertion and returns false. Correct.
- `PersistentPreRunE` skips resolution for `WebHookVerb`, so the verb does its own hub resolution. Correct.
- `Event` JSON: `session` is `omitempty`, so lines written before this change decode the same and re-encode byte-identical. Correct.

**Findings**

1. LOW, design. `internal/shuttleengine/claudeengine/weblog.go:55-57`: a WebSearch or WebFetch call whose `tool_input` is missing or null logs a line with an empty `what`.
   - `json.Unmarshal(nil, &fields)` fails and the error is ignored.
   - `compactJSON(nil)` then fails `json.Compact` and returns `string(raw)`, which is `""`.
   - The doc comment (`weblog.go:33-36`) promises that "the whole tool input" stands as the target so a renamed field "still leaves a trace". With no tool input, the line carries neither a target nor any sign of why it is empty.
   - Evidence: `weblog.go:49-57` and `compactJSON` at `weblog.go:62-68`.

No other finding: every other branch traced correctly.

Tool calls:
1. `replayer.go` merge loop, `Recorder.prune` and the replay caller grep: I had seen only the diff's hunks of `mergeByLineID` and `prune`, not their bodies.
2. `appendToFile`, `fsx.AtomicWriteBytes` and `agentname.TaskSlug`: I needed whether the first web log write creates its directory, and what slug an empty or unparseable strand gives.
3. `fabricengine/replay.go`, the `runByEntryApply` caller of `Replayer.Apply`: I needed how a failure partway through `Apply` is handled.

I created no throwaway repositories.
