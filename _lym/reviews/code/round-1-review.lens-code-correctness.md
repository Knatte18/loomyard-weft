```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `96a7c484..HEAD`, read-only. I ran no tests; every result below is a trace by reading.

## Functions and branches run

**`slackengine/away.go`**
- `Line`: zero value, On, and back with a `Since`. Correct.
- `ReadAway` / `AwayOrchs`: missing file gives present or an empty list, undecodable file gives an error. Correct.
- `WriteAway`: nil map, repeat (keeps `Since`), other orch untouched, write failure. Correct.
- `MarkAnswered`, `dropAway`: orch absent from the file. Correct.

**`slackcli/hook.go`**
- `promptLine`:
  - present; away with a `[creel]` line; pointer already carrying the line; typed line; caller outside the pane; read or write failure. Correct.
  - operator's slash command. Incorrect (F4).
  - idle wake. Unproven (F3).
- `replyHook`:
  - present, button off, nothing unanswered, log failure, normal answer. Correct for that turn.
  - empty reply, failed post, failed mark. Incorrect on the next turn (F2).
- `latestUnanswered`: relay notice, other reader, already answered id, no entries. Correct.
- `hookOrch`: non-orch strand. Correct.

**`slackcli` verbs and toggle**
- `away`: no orch, button off, not configured, relay started, first read refused. Correct.
- `back`, `awayOrch`. Correct.
- `setAway`: unchanged, and changed with a failed post (undo and redo sends the notice). Correct.
- `toggle away` in both states, unknown name; `barLine` with empty dir, no orch, unreadable state. Correct.
- `stopRelay`: mark fails, stop fails after the mark (a rerun repairs it). Correct.

**`slackengine/start.go`**
- `ensure`: not configured, no button on, away only from an orch with its button off, Stopped both ways, live, waiting, 5th young death, spawn failure. Correct.
- `countStartFailures`: count at the cap, zero spawn time, healthy lifetime. Correct.

**`slackengine/inbound.go`, `keeper.go`**
- `setAway`, `status`, `awayChanged`: failed write, failed post, unchanged. Correct.
- `awayOnOperatorMessage`: failed write still forwards, correct. Old or retried message, incorrect (F5).
- `retire`: `dropAway` and `dropForwarding` errors joined, retried. Correct.

**`orchengine`, `orchcli`**
- `WithPresence`: empty path, read failure (logged), present, away. Correct.
- `launchOrch`, `resumeOrch`. Correct.
- `startClearing`, `startAutoReload`, resuming-phase `ResumeContext`: state changes before the pointer is typed. Incorrect (F1).

**`claudeengine`**
- `isLaunchLine`: pointer, skill load, multi-line text. Correct.
- `HookInput`, and `HookOutput` for prompt, stop and tool, with and without echo. Correct.
- `turnHookStep` with each redirection. Correct.

**`beamcli`, `reedcli`, `reedengine`**
- `orchAway`: empty slug, geometry failure. Correct.
- `autonomy-set`: unknown level, no worktree, same level. Correct.
- `autonomyStateLine`: empty dir, unreadable level. Correct.
- Toggle formats with an empty state line; auto click at `full`, at `halts`, and double-clicked. Correct.

## Findings

**F1. MEDIUM, design. `internal/orchengine/watcher.go`, `startClearing`; the same in `watcher_reload.go`, `startAutoReload`.**
- **Summary:** the pointer typed after a clear, compaction or reload can state an away state that has since ended.
- **Case:** the operator is away when `startClearing` stores `PendingResume = WithPresence(...)`. `tickClearing` then waits for `/clear` "however long the orch stays busy". The operator types in the pane or clicks `away`, which makes them present. The stored pointer is still typed as "The operator is away since …".
- **Why nothing corrects it:** `promptLine` returns "" while the state is present, and `/clear` removed the earlier "operator is present" line. The orch goes on treating the operator as away.
- **Evidence:** `watcher.go` `startClearing` and `tickClearing`; `watcher_reload.go` `typeReloadStep` sends `st.PendingResume` verbatim; `hook.go` `promptLine`, `if !away.On { return "", nil }`.
- **Fix note:** `hookDelivered` compares the mark's text with `PendingResume`, so the state must be added where the text is delivered without breaking that match.

**F2. MEDIUM, design. `internal/slackcli/hook.go`, `replyHook`.**
- **Summary:** after a turn whose answer was not posted, the next turn's unrelated reply goes to Slack as the answer.
- **Case:** the orch reads operator message #7 and its turn ends with an empty final text, or `PostTagged` fails. `Answered` stays below 7. The next turn, started by a run notice, finds #7 unanswered and posts its own reply.
- **Against the record:** no other turn's reply may reach Slack. The log line for a failed post says "the reply is lost to Slack", which does not tell that the next one is sent instead. The failed `MarkAnswered` branch admits the same in its own log text.
- **Evidence:** `replyHook`, `if reply == "" { return nil }` and the `PostTagged` error return, both before `MarkAnswered`.

**F3. MEDIUM, design. `internal/slackcli/hook.go`, `typedByOperator`.**
- **Summary:** nothing I read shows what prompt text an `asyncRewake` wake hands the hook, and a wrapped one would end the operator's away.
- **Case:** any non-empty prompt that does not open with `[creel]` or `[lym` counts as typed. If the wake reaches the hook behind other lead text, such as a `system-reminder` tag, each mail to an idle orch sets the operator present. If the wake fires no prompt hook, the mail turn carries no away line. The label `[creel] Mail that arrived while you were idle:` helps only if it opens the prompt.
- **Evidence:** `hook.go` `typedByOperator`; `claudeengine/settings.go:204-208`; `creelengine/doc.go:187`, which says Claude Code rewrites parts of the wake body; `signals.go:223`, which empties only task notifications and slash commands. My search of `internal` and `docs` found no recorded wake payload.
- **Certainty:** an unproven branch, not an observed failure.

**F4. LOW, design. `internal/slackcli/hook.go`, `promptLine`, with `claudeengine/signals.go:223`.**
- **Summary:** a slash command the operator types in the pane does not end their away.
- **Case:** the operator types `/some-skill do X`. `typedInstruction` returns "", so the hook adds "operator is away since …" to a turn the operator started. The record says a line typed in the orch's pane ends away.
- **Limit:** lym types `/clear`, `/compact` and `/reload-plugins` there itself, so only other commands can be told apart.

**F5. LOW, design. `internal/slackengine/inbound.go:766`, `awayOnOperatorMessage`.**
- **Summary:** a Slack message older than the operator's return sets them away again.
- **Case:** a message is written while the relay is down. The operator comes back and types in the pane, then the relay starts and reads the message. `WriteAway(..., true, in.clock.Now())` ignores `message.TS`. A message retried for up to five minutes re-sets away on each attempt in the same way.
- **Evidence:** `handle` calls `awayOnOperatorMessage(orch)` before `forward`, with no comparison of the message's time to `Away.Since`.

## Tool calls
1. `away.go`, `records.go`, `toggle.go`: the summary held only outlines, not the branches.
2. `start.go`, `relaystate.go`: the same, for `ensure` and the failure count.
3. Diff of `shuttleengine`, `orchengine` prompt files, `orchaway.go`, `keeper.go`: exact hook parsing and output code was missing.
4. `inbound.go` 440-545, `launchnote.go`, `bar.go` spans: `awayChanged` and the note join were missing.
5. `typedInstruction` and a search for the wake text: needed for the prompt hook's non-typed inputs.
6. Diff of `reedengine`, `reedcli`, `beamcli`: exact toggle formats and click line were missing. The output was cut near the end of `panebin.go`, so I did not read what follows it.

I created no throwaway repository.
