```yaml
lens: guard-reach
outcome: reported
```

guard-reach lens: whether each guard, refusal and test row the cards add can be reached.

**Per guard, reachable or not**

- Card 1: the two clock-advance assertions in `TestRun_Interrupt_PlaysEscape` and `TestRun_InterruptAndSend_RefuseAgentlessShellPane` are reachable. Every helper call site is listed, and each re-signed helper receives a clock its caller already holds.
- Card 2: the failing run-id source row is reachable. `createRunDir` runs first in `Runner.launch`, before `Prepare` and reed (`run.go:714–719`). The unset-source row and the set-source row are reachable.
- Card 3: the failing session-id source row is reachable. `newSessionID` runs before the first artifact write, `os.WriteFile(promptPath…)`; that is lines 59–61 against 93 of the `claudeengine.go:155` span.
  - The resume branch that calls no source is reachable, but no row covers it.
  - The registry liveness rows and the config-dir-excludes-home row are reachable.
- Card 4: three guards are reachable:
  - the capture command's "not a writable directory" exit 0, through the row whose capture directory's parent is a regular file;
  - the unparsable `LYM_HOOK_STAMP_AT` fallback to the clock, through a `TestRecordEdit` row;
  - the stamp substitution, through the `TestRecordingHooks_AppendStampThenPayload` row.

  The 100000-number bound has no reaching input or test. It is a bound and not a refusal, so it is not flagged.
- Card 5: the `ReplayHookCommands` errors are reachable through the missing-file and undecodable rows. The filters that drop creel's mail command and its async waiter are reachable through rows. The `SessionStart` source-matcher branch is not reached by any row (finding 4 below).
- Card 8: most `Check` refusals are reachable through `TestRecorder_Check` rows with a hand-given `GitView` sequence. Two are not:
  - In the live `conflict-resolved` recording, the two-parent-commit, merge-commit and index-change refusals are reached by lym's own merge conclusion (finding 1 below).
  - The `CLAUDE_CONFIG_DIR`-names-no-bound-directory secret source and the closed account-variable list have no row (finding 3 below).
- Card 9: `TestNoRecordingWorld_FailsTheFirstCallNamingIt` is reachable and spawns nothing:
  - `Runner.launch` goes `createRunDir` → `Prepare` → `AddStrand`.
  - Reed's session spawn uses the told Outside's tmux when `toldTmux` is set, so `exec.Command` is skipped (`reedengine/lifecycle.go:476–488`).
  - `ExpectUnanswered`, the one-minute spawn bound, and the process read before the first `ProcessRead` are reachable only through card 12.
- Card 12: four rows are reachable:
  - `FailsACallTheRecordingCannotAnswer`: `Shuttle.Run`'s error returns from `Resolve` with no `MergeAbort`, so "merge still in progress" holds (`mergeresolve.go:101–106`).
  - `EndsWhenOutOfAnswers` reaches stuck: a non-done outcome goes to `abortAndStuck` (`mergeresolve.go:109–114`, `193`).
  - `RunsTheWorldsLym` (decoy on the host `PATH`) and the Stop/creel row.

  `ReplaysToTheRecordedOutcome` is reachable only if the recording exists, which finding 1 blocks.

**Findings**

1. **BLOCKING**, design. Location: `_lym/plan/08-llmrec-recorder.md` (`Recorder.End`, `Check`) and `_lym/plan/11-conflict-resolved-scenario.md` (`TestConflictResolved_RecordsALiveSession`).
   - Summary: no card says when `Recorder.End` runs relative to `Resolver.Resolve`'s conclusion. After the session returns done, `Resolve` itself calls `MergeStageResolved`, `MergeStageTracked` and `MergeContinue` (`internal/mergeresolve/mergeresolve.go:135–141`). That makes a two-parent merge commit, moves the branch and changes the index.
   - If the final snapshot comes after `Resolve` returns, card 8 refuses lym's own conclusion as an agent change. Three refusals fire: "a commit with more than one parent", "a commit while a merge was in progress at Begin", and the index change. Card 11 also asserts a resolved outcome and card 12 a concluded merge, so every `conflict-resolved` take is refused and no recording can be saved.
   - Fix: card 8 or card 9 ends the recorder at session end, for example when the runner's `Run` returns, before the issuing module acts on the worktree. Card 11 states that order.
   - Evidence: `internal/mergeresolve/mergeresolve.go:101–144`.
2. **MEDIUM**, design. Location: `_lym/plan/11-conflict-resolved-scenario.md` (`Recorder.Begin` through `Recorder.SessionIDSource`).
   - Summary: `Begin` finds the run directory as "the one directory under the run-dir root that was not there at `NewRecorder`". `Resolve` can run up to `maxConflictAttempts` sessions (`mergeresolve.go:95`).
   - A second attempt calls the source again. `Begin` then runs twice, and the second time it sees two new directories. The cards give that state no handling, and no row reaches it.
   - Fix: refuse or define a second `Begin`, for example "Begin on a recorder already begun fails naming the second session", with a row.
   - Evidence: `internal/mergeresolve/mergeresolve.go:95–101`.
3. **LOW**, scope. Location: `_lym/plan/08-llmrec-recorder.md` (`TestRecorder_Check`).
   - Summary: two secret sources in the refusal have no row reaching them: `CLAUDE_CONFIG_DIR` when it names no bound directory, and the closed account-variable list (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN`). The rows cover only credentials values and an env-module variable.
   - Fix: add a row with `ANTHROPIC_API_KEY` set in the options environment, whose value is in a tmux answer.
   - Evidence: card 8, the refusal's secret bullet and the rows paragraph.
4. **LOW**, scope. Location: `_lym/plan/05-shuttleengines-caller-seams.md` (`TestNewForWorktreeWithSeams`).
   - Summary: no row reaches the `SessionStart` matcher branch, which matches the payload's `source` against `startup|resume|clear` and `compact`. That split is installed only when `contextAfterCompaction` is non-empty.
   - A replayed `SessionStart` is a hook every recording holds. Without a row, a wrong source match, which would replay the compaction command or no command, goes unseen until a `tier1` replay.
   - Fix: add a row of `SessionStart` with `source: "startup"` over settings built with a compaction context.
   - Evidence: `internal/shuttleengine/claudeengine/settings.go:78–82`, `560–564`.

**Tool calls**

1. `grep` of `mergeresolve.go` for the Resolve, session, stage, continue and abort lines: the manifest held only the test list, not `Resolve`'s flow.
2. `sed` of `mergeresolve.go:95–130` and `180–200`, and of `claudeengine.go` `Prepare`: needed the session-error and abort paths, and the order of the id mint against the writes.
3. `grep` of `mergeresolve/deps.go` for `Shuttle`, of `Prepare`'s early writes, and of reed's spawning files: needed the world-runner-as-Shuttle seam and the tier0 spawn path.
4. `grep` for reed's watchdog spawn on the `AddStrand` path: checked whether the no-recording `tier0` test spawns.
5. `grep` of `panebin.go` and `lifecycle.go` for `exec.Command`: located reed's server spawn.
6. `sed` of `reedengine/lifecycle.go:476–492`: confirmed a told Outside's tmux skips `exec.Command`.
