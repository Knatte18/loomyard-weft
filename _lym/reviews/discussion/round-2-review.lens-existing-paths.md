```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced the code that already writes or reads each state the record's decisions introduce or change.

**Paths traced, by decision**

- **D3, stamp-time variable vs `recordingCommand`** (`claudeengine/settings.go:478`): survives. Every recording hook's `date` stamp can read the variable.
- **D3, stamp-time variable vs the edit-record hook** (`lym shuttle hook-edit`, `shuttlecli/hookedit.go:47-57`, then `shuttleengines.EditRecorder`, then `Claude.RecordEdit`): breaks. The stamp comes from `c.now()`, which is `time.Now`, not `date`, so the variable never reaches it (`claudeengine/editrecord.go:69`, `shuttleengines.go:363-372`).
- **D3, edit-records reader** (`shuttleengine/editloop.go:149-170`, `watchEditLoops` folding stamps against `run.clock.Now()`): breaks under replay. The edit-record stamps are on wall time while the window is on the replay clock.
- **D3, stamp-time variable added to `claudeengine.ScrubbedEnv`** (read by `shuttleengines.EnvScrub` for reed's server spawn): survives.
- **D3, `inputSleep` swapped by tests** (`shuttleengine/run_test.go:1523-1530` `stubInputSleep`): survives. D3 already moves those tests to the clock.
- **D3, run-id source vs the other run-directory paths** (`copyManifest`, `saveRunState`, `sweepOrphans` at `rundir.go:409` comparing `r.clock.Now()` with directory mtime): survives. Sweeping takes only strands gone from reed state, and the replay's own strand stays in reed's state.
- **D3, `claudeengine.LymBinary` package var** (readers `claudeengine.go:243`, `command.go:507`, the python-guard hook): survives, since the `lym` path seam replaces it.
- **D3, config-dir seam vs `knownConfigDirs`** (`transcriptread.go:41-75`: accounts' config dirs, env module, `$HOME/.claude`): survives as far as the record states. The seam covers every reader of them in the engine.
- **D2, activity stamp hook** (`touch` of `activity-stamp`), read only by `ReadAgentActivity` (`activity.go:237`, using `time.Now`), not by the wait loop: survives.
- **D2, batching-nudge hook verb**, which waits for the call to reach the transcript in real time (`batchingnudge.go:120-126`): breaks on ordering. See finding 2.
- **D2, Stop command whole in a hub** (`creelStopHookCommand`), with its delivery step gated by the flag file: survives.
- **D1, reed boot poll** on real `time.Now`/`time.Sleep` (`reedengine/lifecycle.go:516-560`): survives. The poll count follows the recorded has-session answers, as in `tmuxrec` today.
- **D1, reed's `OpenWindow` temporary name from `os.Getpid()`** (`reedengine/window.go:110`): not on a strand-spawn path. No finding.
- **D7, fix review through `deps.FixerSeats.Run`** (`fixreview.go:225`) with `FinalizeFixReviewRounds` at 1 (`finalize.go:1471`): survives. A rejection reaches `haltReviewCapped`.

**Findings**

1. **MEDIUM**, class `design`, location `_lym/discussion/decision-record.md:140`
   - **Summary:** D3's stamp-time bound says a spawned process stamps the events that feed the edit-loop watch from the variable, but the edit-record stamp never reads it.
     The replayed `lym shuttle hook-edit` builds the Claude engine through `shuttleengines.EditRecorder` and stamps each edit record with `Claude.now`, which is `time.Now`.
     The variable covers only `recordingCommand`'s `date`.
     `watchEditLoops` folds those wall-clock stamps against the runner's replay clock, so in replay the edit-loop window compares two time bases.
   - **Evidence:** `internal/shuttleengine/claudeengine/editrecord.go:69`, `internal/shuttleengines/shuttleengines.go:363-372`, `internal/shuttleengine/claudeengine/settings.go:478`, `internal/shuttleengine/editloop.go:166`.
   - **Fix:** Either extend D3's stamp-time seam to `Claude.RecordEdit`'s stamp, so `hook-edit` takes the variable when set, and name that production change in Scope.
     Or state in D4's time-base bound that edit-record stamps stay on wall time, and say how the world keeps the edit-loop watch from misreading them, for example a runner with no notifier.

2. **LOW**, class `design`, location `_lym/discussion/decision-record.md:79`
   - **Summary:** D2 gives a captured hook and the provider-file writes its snapshot first shows the same position, but never says which fires first.
     The replayed batching-nudge verb rereads the transcript every 25 ms, up to 80 times, in real time, waiting for the call it judges.
     If the hook fires before its own snapshot's transcript effect, each PostToolUse hook can block about 2 s of real time and read no call, a wait no replay clock covers.
   - **Evidence:** `internal/shuttleengine/claudeengine/batchingnudge.go:120-126`, `internal/shuttleengine/claudeengine/batchingnudge.go:313`.
   - **Fix:** In D2 or D4, order a replayed hook after the provider-file and worktree effects its own snapshot shows, so the transcript already holds the call when the hook runs.

**Tool calls**

1. Grep for the tests that swap `inputSleep`, the `hook-edit` verb's wiring and the shuttle CLI's engine construction: the manifest held only the definitions.
2. Read `shuttlecli/hookedit.go`, the shuttle CLI's pre-run guard and `shuttleengines.EditRecorder`: these showed how the spawned `lym` builds the engine that stamps edit records.
3. Read `reedengine/window.go` around the pid-named temporary window: to check whether a strand spawn reaches that pid-named tmux argument.
4. Grep for the readers of the activity stamp and other directory mtimes in `internal/shuttleengine`: to check whether the wait loop reads the touched stamp against the replay clock.
