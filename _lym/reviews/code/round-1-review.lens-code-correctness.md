```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: case run, result**
- `childSpawnError`, case `StartPausedKind`: the output `{"error":"pause: …","kind":"paused","ok":false}` with runErr `exit status 1`. `childRefusalKind` returns `paused`, and the result is `MarkRefusal(RefusalPause, "exit status 1: …")`. `Error()` is the wrapped text and `errors.Is(…, runErr)` holds. Correct.
- `childSpawnError`, empty output: it returns runErr unmarked before the kind is read. Correct, since an empty output carries no envelope.
- `childSpawnError`, output over `maxChildOutputInError`: the kind is read before the cut. Correct.
- `InnerRun.Call`, first spawn returns the marked error: it is wrapped `%w` as "spawn inner shed run …: %w". `stepLocked` sees `callErr`, `MarkTransient` wraps it again, and `RefusalOf` finds the mark through both wraps. `persistFailed` writes `refusal: "pause"`. Correct.
- `resumeAwaitingChild`, spawn returns the marked error: it is neither `ErrChildNotParked` nor `ErrChildDriverBusy`, so `hardEnd(fmt.Errorf("…: %w", spawnErr))` runs. The error reaches the step and is persisted as marked. Correct.
- Binary re-step spawn returns the marked error: it is logged and swallowed and makes no stop. Correct, since no status is written.
- `WriteFailedStop` calls in the shedverbs loop after a step's own failed write: the status already reads failed, so the call returns `NotRunning` and the mark survives. Over a running status it writes failed and clears `Refusal`, which is right because that failure is unmarked. Correct.
- `persistMarked` running write at the next step start: `Refusal` is cleared. Correct.
- `persistTransient` and `persistRouted`: both pass `""`. Correct.
- `Goto` and `Relaunch`: both clear `Refusal`. Correct.
- `refuseRestart` → `refuseCovered`: an unreadable geometry or record returns nil and is only logged. `CoveredError` is the only non-nil return, so the kind `paused` is set only for a live covering pause. Correct.
- `start.go:546`, the in-loop `refuseRestart`: under `childStartArgs`' `--no-wait`, the loop does not reach this site. When it does, no earlier kinded envelope precedes the paused one, so `childRefusalKind` still finds `paused`. Correct.
- `MarkRefusal`: an empty kind and a nil err both return err unchanged. Correct.
- `RefusalOf`: nil and unmarked errors both return `""`. Correct.
- `handedBackByPause`:
  - awaiting → false. Correct.
  - failed or blocked with the mark → true; without it → false. Correct.
  - paused → true. Correct.
  - cancelled → true, through the default arm. See F2.
- `nextPauseEpisode`, done → nil. Correct.
- `nextPauseEpisode`, uncovered with no previous episode → nil. Correct.
- `nextPauseEpisode`, uncovered with a lifted episode whose `HandBack` the run still stands at: the episode is kept. Correct for a hand-back this binary stored; see F1 for one an older binary stored.
- `nextPauseEpisode`, covered with an unlifted previous episode:
  - the stop moved to a marked failure → it becomes the `HandBack`. Correct.
  - the stop moved to an awaiting or unmarked stop → `HandBack` is nil, and an earlier hand-back is dropped. Correct, since the run moved off it.
  - the stop is nil → `HandBack` is nil. Correct.
  - the stop equals `Before` → the previous `HandBack` is kept. Correct.
- `nextPauseEpisode`, covered with a lifted previous episode where the stop equals `previous.HandBack`: the `HandBack` is kept and `handedBackByPause` is not re-checked. Correct for this binary's own records; see F1.
- `nextPauseEpisode`, default branch, first sight while covered:
  - an unmarked failure recorded after the pause → no `HandBack`. Correct.
  - a marked one → `HandBack` is set. Correct.
  - a stop older than the pause → no `HandBack`. Correct.
- Several stops under one stretch (paused, then an unmarked failure, then a marked failure): the `HandBack` goes paused, then nil, then the marked failure. Correct.
- `DobbyRuns` view: `RefusalKind(run.status.Refusal) == RefusalPause`. An empty or unknown kind gives false. Correct.

**Findings**

- **F1 — LOW, design**, `internal/dobbyengine/pauselift.go`, at the `case previous != nil &amp;&amp; sameStop(stop, previous.HandBack)` arm and the `!run.Covered` branch.
  - A `HandBack` already stored in the dobby state record by the earlier binary is still resumed at the lift, whether or not `handedBackByPause` accepts it. This applies to an awaiting or unmarked failed stop.
  - Neither branch re-checks it, so the first lift after the upgrade can still silently resume a stop the pause did not cause.
  - Evidence: `pauselift.go`, `nextPauseEpisode`'s `!run.Covered` block (`episode.HandBack == nil || !sameStop(...)`) and the second `switch` arm. `liftResumeOwed` checks only `HandBack != nil` and `sameStop`.
- **F2 — LOW, consistency**, `internal/dobbyengine/pauselift.go`, `handedBackByPause`.
  - The doc says it accepts "a paused stop", but the default arm returns true for every state other than awaiting, failed and blocked, cancelled included. `stopOf` gives a stop for any state but running, and `nextPauseEpisode` returns early only for done.
  - So a cancelled run becomes a hand-back. In practice `liftResumable` most likely refuses it, since its verdict is not to act.
  - Fix: name `runStatePaused` in its own arm and return false by default.
  - Evidence: `pauselift.go` `handedBackByPause`; `passes.go:118` `drivable` (running only); `shedengine/status.go:29` `StateCancelled`.
- **F3 — LOW, consistency**, `internal/shedengine/status.go`, the `Refusal` field doc, and the `shedengine/doc.go` "The refusal mark" paragraph.
  - Both claim every write other than the failed write clears the field. `shedrun.FinishCancel` sets the state to cancelled through `updateStatusIfPresent` without clearing it, so a cancelled status can carry `refusal: "pause"`.
  - The stale mark has no effect, because the dobby reads it only for failed or blocked states. The documented invariant is still false.
  - Evidence: `internal/shedrun/intents.go:54-61`.

**Tool calls**
1. `sed`/`grep` of `internal/battencli/wire.go:526-607` (`childSpawnError` body and `childRefusalKind`), `internal/loomcli/start.go:538-552` and `620-634`, and `internal/loomcli/resume.go:330-348`. My context held the diff hunk but not the kind parser, nor the code around the `refuseRestart` call sites that decides which envelope the child prints first.
