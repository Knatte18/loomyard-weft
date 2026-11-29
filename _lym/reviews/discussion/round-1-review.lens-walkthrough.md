```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism end to end on one concrete case.

**Decisions walked**

- **D1:** the queue's conflict row, with the real runner over the engine from `shuttleengines.NewForWorktree` and a reed built by `NewOver` over a replay `Outside`. Purpose not met: the launch's run-directory paths cannot be bound (F2).
- **D2:** the fixer-fixed turn's edit, the after-edit hooks and the Stop hook, in a hub run where `dirs.Board` is set. Purpose not met:
  - the hooks D2 runs call a bare `lym` from `PATH` (F1);
  - the Stop command is one merged creel command (F3);
  - effects found by comparing roots carry no order (F4).
- **D3:** the stamp-time variable, the capture step, the session id and the process reads, through one launch. These held for their own reads. The lym path seam misses the bare-`lym` hooks (F1).
- **D4:** binding the recorded launch line, and the clock against the run deadline the fixer rows set. Purpose not met (F2, F5).
- **D5:** the `tier0` readers over a recorded hook payload and screen. Held.
- **D6:** the `fixer-fixed` turn as written, ending done after an uncommitted edit and a report, through the real fixer gate `fixerSession.judge`. Purpose not met (F6).
- **D7:** the row `ACulpritLeaderWhoseFixPassesLandsAlone`, plus the spent rows with `onRun` and run counters. Purpose not met (F5, F6, F7).
- **D8 and D9:** no mechanism to walk. Nothing found.

**Findings**

F1 — BLOCKING, design. Location: D2 and D3 in `_lym/discussion/decision-record.md`.
- D2 says replay runs "the hidden `lym` hook verbs" and that "no bare `lym` from `PATH`" runs. But those verbs are bare `lym` commands.
  - The batching-nudge hook is `"lym shuttle " + BatchingHookVerb …` (`internal/shuttleengine/claudeengine/batchingnudge.go:99`).
  - The edit-record hook is `"lym shuttle " + EditHookVerb …` (`editrecord.go:27`).
- Both are installed by default: `batching_nudge.enabled: true` (`claudeengine/template.yaml:11`) and `edit_loop_edits: 3` (`shuttleengine/template.yaml:15`), added in `buildSettings` (`settings.go:583-597`).
- D3's lym path seam reaches only `LymBinary`, which covers the python guard and the status line (`claudeengine.go:243`, `settings.go:266,369`). So a replay runs whatever `lym` is first on the test's `PATH`, often the operator's installed one, not the `lymbin` build.

F2 — BLOCKING, design. Location: D4's placeholder list.
- Every recorded launch path sits under the run directory `.lym/shuttle/&lt;runID&gt;`, and `runID` comes from `crypto/rand` (`internal/shuttleengine/rundir.go:56-63`, `runDirRoot`). That covers the settings path, the prompt pointer, `events.jsonl` and the append-prompt file (`claudeengine.go:219-316`).
- D3 seams only the engine's session id. D4 binds "the bound directories", but this directory is minted inside `Runner` after the world is built.
- `tmuxrec`'s bindings are a fixed map given to `NewReplay` (`tmuxrec.go:205,260`). So the launch's `send-keys` and `new-window` arguments cannot match, and no seam or bind-on-first-sight rule is stated.

F3 — MEDIUM, design. Location: D2's hook bullet and the D2/D5 acceptance criterion.
- In a hub run, `creelFlagDirPosix != ""` (`claudeengine.go:262`, `settings.go:598-604`). The Stop recording is then one command, `creelStopHookCommand`, which runs creel's delivery and the recording together (`settings.go:135-141`).
- A selection that runs "the events recording … never creel's" can only run or skip that whole string. The acceptance criterion's "runs the events recording and never creel's commands" cannot both hold for one command. The safe case, where the flag file is absent, is not stated as the bound.

F4 — MEDIUM, design. Location: D2's recorder paragraph.
- Worktree writes and commits come "by comparing the bound roots", and provider files are taken from the config directory. An end-state comparison yields one content per path and no position against the tmux calls or the hooks.
- D4's firing rule needs that position: "fires when the replay passes the call it preceded…". So does the edit hook, which hashes the edited file's content at hook time (`editrecord.go:30-38`). A transcript the wait loop reads mid-turn also needs it (`send.go:503`, `prober.go:129`).
- When or how often the recorder snapshots the roots is not stated, so a repeated write or an appended transcript cannot be placed.

F5 — MEDIUM, design. Location: D4's clock, together with D7.
- Replay time jumps to recorded offsets on the runner's clock. The fixer rows set `deps.Config.FixerTimeoutMin = 1` (`internal/loomcli/finalize_queue_integration_test.go:85`).
- The fixer table's deadline is `turnLimit * turnsLeft`, one minute (`internal/landingshed/fixerrun.go:120,154`). A live fixer turn recorded past 60s of offsets would pass the run deadline on the replay clock and end as a timeout, not done.
- D4 makes the model and effort the scenario's config, but leaves out the row-set turn limit.

F6 — BLOCKING, design. Location: D6's `fixer-fixed` scenario, together with D2 and D7.
- After the turn, `fixerSession.judge` halts when the tree is dirty (`fixerrun.go:314-330`). D6's `fixer-fixed` only "edits the file … and writes its report", with no commit, so it reaches the dirty halt, not a landing.
- The queue row it replaces fixes by `git rm fail.txt` plus a commit, against the gate `test ! -e fail.txt` (`finalize_queue_integration_test.go:1849-1856`, `:1731`).
- D2 refuses a recording that deletes a file or changes the index. D7 rebuilds only the conflict from scenario data, not the shared `culprit` gate fixture that the bisect rows also read. So the recorded fix cannot satisfy that row's gate.

F7 — LOW, consistency. Location: D7's `spentFixerSeats` bullet.
- Rows pin `seats.runs != 1` and state read inside `onRun` (`finalize_queue_integration_test.go:404-425`, `:1783`, `:1869-1876`). D7 keeps a passing wrapper only for `finalizingSeats`.
- The spent fake also "leaves no report" (`:198`), while `fixer-spent` writes one. That changes which report path these rows exercise, and the record does not mention it.

**Tool calls**

1. Grepped the engine and shuttle templates for the `batching_nudge` and `edit_loop_edits` defaults, and `landingshed/fixerreport.go` for spent-report handling. My context lacked both hooks' install defaults.
2. Grepped `landingshed/fixer.go`, `fixerrun.go` and `seatengine/engine.go` for re-prompt and gate attempts. My context lacked how the fixer gate re-prompts.
3. Read `landingshed/fixerrun.go` 120–175 and `fixerSession.check`/`judge`. My context lacked the fixer table's timeout and the dirty-tree judgment.
