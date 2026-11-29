```yaml
lens: walkthrough
outcome: reported
```

**Walkthrough lens — findings**

1. **BLOCKING — D6/D7 (with D4): a recording made in one module's fixture does not replay in the queue hub.**
   Case: `conflict-resolved` recorded by the `mergeresolve` `tier3` test, replayed by a `loomcli` queue row. The recorded tmux args spell more than paths: the window name from the role (`-n pr-reviewer`), the pane cwd shaped `{hub}/{session}` (worktree must sit directly under the hub, named as the reed session), the strand colour (`@strand_color colour205`), the strand name carrying the hub shortname, and the launch command's model, effort, skills and flags. D4 binds only paths and session id, and lets the replaying test set only the model choice. `tmuxrec` meets this today by fixing every identity in its world (`Shortname = "tr"`, `WorktreeName = "pr-session"`, one fixed `SessionSpec`). The mergeresolve fixture, the landingshed fixture and the queue hub differ in shortname, worktree layout and config, so every such difference is an unanswered call and D7's rows fail. The record needs a decision: either each scenario fixes the world identity (shortname, worktree layout, role, segment, the config that shapes the launch) that both the recorder and every replayer must build, or the recording binds those values as placeholders. Evidence: `tmuxrec/testdata/session-start-stop.json` `new-window … -n pr-reviewer -c {hub}/{session}`; `tmuxrec/session.go` constants.

2. **MEDIUM — D2: hooks that write nothing to `events.jsonl` are never captured, so replay never fires them.**
   Case: an edit during `fixer-fixed`. The recorder takes payloads "from the events file the run's own hooks wrote", but `recordingCommand` (stamp + `cat >> events`) serves only the recording hooks (Stop, UserPromptSubmit, SessionStart, PermissionRequest, PreToolUse). The after-edit and after-tool-call hooks run `lym hook-edit`/`hook-batching` and the activity-stamp `touch`, none of which appends a payload to the events file. So nothing records those events, replay never runs their commands, and the batching nudge state and activity stamp they write never appear — contrary to D2's purpose "lym's own hook glue and hidden hook verbs write … their state files". The recorder needs another payload source (e.g. wrapping each declared hook command while recording), or the record must bound which events replay.
   Evidence: `claudeengine/settings.go` `recordingCommand`, `activityStampHook`; exploration's hook-type account.

3. **MEDIUM — D4 vs D1: the replay clock needs recorded times the format does not have.**
   Case: replay passes call *i*, jumps the clock to call *i*'s recorded time. D1 puts the tmux part in `tmuxrec`'s call format; `tmuxrec.Call` has no time field. D4's clock has no input. The record should state that each `llmrec` call (and effect) carries its recorded offset from the run's start.

4. **LOW — D2/D4: replayed hook stamps carry replay wall-clock time, not the replay clock.**
   The stamp line is `printf … "$(date -u …)"`; a replayed hook writes real wall time while the runner's clock reads recorded times. Any reader comparing a stamp's `at` to `Now` sees days of skew. The record should state whether any reader uses the stamp time; I did not find the reader.

5. **LOW — D7 default world: "a world whose replay holds no answer" has no stated construction.**
   World building takes a recording (OS check, startup timeout, bindings); an empty world needs a stated mechanism (an empty scenario or a recording-less constructor).

6. **LOW — D7: replayed sessions change what the rows observe.**
   `fixer-spent`'s real chair must write its report for a done outcome, where `spentFixerSeats` wrote none; `conflict-resolved`'s file content is whatever Claude wrote, where `resolvingShuttle` wrote `"resolved\n"`. The rows' assertions on the report and the landed content must follow the recording; the record does not say so.

**Each decision — case — purpose**
- D1 — PR-style world over the real engine — met, given D3's seams.
- D2 — edit during fixer-fixed — not met for post-tool hooks (F2).
- D3 — session id minted on replay — met.
- D4 — clock jump on call *i* — not met, no time field (F3); out-of-answers deadline holds (reads re-answered from latest match).
- D5 — tier0 reader over payload stream — met (corpus cases already parse stamp-free lines).
- D6/D7 — conflict recorded in mergeresolve, replayed in loomcli — not met (F1).
- D8, D9 — prose only — met.

**Tool calls**
- grep `recordingCommand` and `"at"` readers in `settings.go` — context lacked the hook command text and stamp readers.
- grep `shuttlefake.Agents` and strand-name args in recordings — needed whether the world's runner config fakes a module and how names appear in tmux args.
- grep `new-window`/`rename-window` in `session-start-stop.json` — to locate the strand-creation calls.
- read `session-start-stop.json` lines 786–835 — to see which identity values the tmux args spell.
