```yaml
lens: existing-paths
outcome: reported
```

**Findings (existing-paths lens)**

1. **BLOCKING — D2/D5: replaying "every command the run's own `settings.json` declares for that event" runs creel's hook commands, which are bare `lym` from PATH and one of which blocks for a day.**
   Evidence: `claudeengine/settings.go` declares `creelMailCommand = "lym creel hook-read claude"` (PostToolUse, and Stop when the mail flag stands) and `creelWaitCommand = "lym creel hook-wait claude"` (the idle waiter hook, timeout `creelWaitTimeout` = 86400s). These name no absolute path, so D3's `lym`-path seam does not reach them: in a test they run whatever `lym` the PATH holds (the operator's installed binary against a real hub's creel) or nothing. A recording holding the idle event makes the replay hold `hook-wait` open. D5's bound ("the hook commands of a run's own settings.json") lets all of this through. The record must say which hook commands replay runs, how a bare `lym` resolves to the test's binary, and that the idle waiter is never run (or runs against the world's own creel).

2. **MEDIUM — D3: the "provider config directory" seam misses the engine's `$HOME` readers.**
   Evidence: `claudeHomeDir` in `audit.go` reads `HOME`, then `os.UserHomeDir`; its callers are `transcriptread.go` (the transcript read), `accountenv.go`, `config.go` and `scope.go`'s `claudeConfigDir`. `shuttleengines.RecordReaders()` builds reading adapters outside any engine set a world builds, so a landing path that reads a run's transcript or usage through them reads the operator's real `~/.claude`. The record never states that the seam covers every `claudeHomeDir` reader and the record readers, so a replay can misread the transcript D2 writes, or read real user state.

3. **MEDIUM — D3/D6: `shuttleengines.NewWithSeams` builds engines told no worktree (`shuttleengine.Worktree{}`), while production launch callers use `NewForWorktree` "so each session runs under its worktree's identity".**
   A world built through `NewWithSeams` launches differently from production (identity/account/env parts of the launch command), so the `tier3` recordings would pin a launch production never sends — against D6's rationale "keeps the recorded launch exactly what production sends". Fix: the seam entry point takes the worktree too, and the record says so.

4. **MEDIUM — D7: strand names in a recording are fixed by the world, while `seatengine` checks the name reed formed against its own.**
   Evidence: `seatengine/engine.go` compares `handle.StrandName()` to the name `agentname.Format(geom.Shortname, geom.Slug, …)` builds (`prompt.go`); `tmuxrec`'s world fixes `Shortname = "tr"` and the window names in its tmux calls spell it. A recording made in `landingshed`'s fixture, replayed under the queue hub's shortname and slug, either fails that check or makes unanswered `new-window` calls. D4/D7 bind directories, session id and `lym` path but not shortname, slug or strand names.

5. **LOW — D2: recorded hook payloads carry paths (`transcript_path`, `cwd`, the session id the engine reads back).**
   D2 says payload replays "as recorded" and D3 holds "every bound directory" as placeholders, but never says payload text is bound like tmux args; without it the Stop payload's `transcript_path` points at the recording machine's path and the engine reads no transcript.

**Paths traced**
- D3 `lym` path: `claudeengine.LymBinary` read in `Prepare`; package var; `claudeengine`'s testmain sets it process-wide — moving it to a seam survives; `codexengine`/`ideengine` keep their own vars — survives. Breaks for creel's bare-`lym` hook commands (F1).
- D3 config dir: `transcriptread`, `accountenv`, `config` via `claudeHomeDir` — breaks (F2); `RecordReaders` — breaks (F2).
- D3 engine entry point: `NewWithSeams` vs `NewForWorktree` — breaks launch parity (F3).
- D2 hook replay: `settings.go` Stop hook merges creel delivery with recording when the mail flag stands — with no flag in replay the stamp is appended, survives; PostToolUse creel read and the idle waiter — break (F1).
- D4 clock: `Runner.SetClock` drives deadlines and ticks — survives; `inputSleep` and `CreatedAt` `time.Now` stay real but short — survives.
- D7 seats: strand-name check against the world's fixed shortname — breaks (F4); default no-answer world — survives as a loud failure.

**Tool calls**
1. Grep for `LymBinary`, `claudeHomeDir`, `claudeConfigDir` readers — context held only the subagent summary, not who reads them.
2. Grep of `settings.go` hook commands, transcript-path sources and seat strand naming — needed to see whether hook commands use the seam path and how seatengine checks names.
3. Read of `settings.go` lines 100–200 and creel's hook verbs — confirmed the bare-`lym` creel hooks and the waiter's one-day timeout.
