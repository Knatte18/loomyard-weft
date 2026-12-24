```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check (fix-code-consistency) of the round-1 fix change set against its surroundings and each finding's set.

Sets left unchecked: none.

1. **LOW**, `internal/slackcli/doc.go:21`, the twin of `internal/slackengine/away.go` `WriteAway` and `internal/slackcli/hook.go` `promptLine`. It still says an unrecorded prompt "is settled at the turn's end or at the next prompt", which the fix made conditional in two ways:
   - F4: a repeated away, such as a Slack message, now drops the undecided prompt, so it is never settled.
   - F8: only a prompt from the orch's pane settles it.

   The `hook` verb's `Long` help in `hook.go` ("decides at the turn's end, or at the next prompt when that comes first") leaves out the same two.

2. **LOW**, `internal/testkit/promptrec` (`provider.jsonl`, `tool_result.jsonl`) and `TestPromptOrigin_Contract`. The contract test compares live entries only with `Remote`, `Typed` and `Queued`, so nothing holds `Provider` or `ToolResult` to the real Claude Code, and the test records none of the kinds again.
   `pattern/PATTERN-test-stand-ins.md` says "A contract test drives the real thing and compares what lym reads from it with the recording" and "Each kind of recording has a `tier3` contract test that can record it again from a live session".
   The package doc does not mark the two as uncovered.

Checked and found consistent:
- **F1:** no hand-written transcript entry is left in any test. The other JSONL files under `claudeengine/testdata` are recordings.
- **F5, F6, F11:** I found no other statement of the old posting rule. `docs/overview.md` already limits the Slack line to what a text reply can settle.
- **F3:** the user-note statements in `contracts`, `docs` and the package docs do not contradict the new row note.

Further tool calls:
- `grep` for `promptSource`/`queueSkipSlashCommands` in tests: my context did not show the whole set of test entries (F1's set).
- `grep` for wording of the old posting rule: needed to rerun the F5, F6 and F11 sets.
- `grep` for Sampler-Session and user-note statements: needed for F3's twins in docs and contracts.
- `sed` over `docs/overview.md` around the reach paragraph, plus a `grep` for undecided-prompt statements: my context held neither.

Throwaway repositories created: none.
