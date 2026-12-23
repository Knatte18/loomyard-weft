```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the goal points of the decision record. That record has only a `## Goal`: no `Added after Discussion` entries and no rulings.

**Decisions**
- G1: a terminal does not stay on the empty, untouched shell window while the session has a live agent. `--focus=false` moves only a viewer on the untouched shell; one who typed stays.
- G2: at hub start each paused or held run gets its session and window back. The window is marked paused and shows the reason, and no agent starts before `lym tender resume`.
- G3: `SCRIBE_NO_SESSION_REMINDER=1` is set on every Claude session lym launches or resumes.

**Changes → decision**

| # | Change | Traces to |
|---|---|---|
| 1 | `viewerOnUntouchedShellLocked`, `terminalinput_{linux,windows}.go`, the `spawn.go` call | G1 |
| 2 | `render/types.go` comment, `reedengine/doc.go` focus text, `--focus` flag and help text | forced by 1 |
| 3 | `shuttlecli/run.go`: `--skill` paragraph moved from the help to the file comment | forced by 2: the help text was already near the 2000-byte cap (`cmd/lym/clitree_test.go:169`) |
| 4 | `pausedwindow.go`, `RestorePausedWorktree`, `restorePausedRun`, `ReopenRunWindow` | G2 |
| 5 | `createCommandWindowLocked` extracted from `OpenWindowIn` | forced by 4 (second call site) |
| 6 | `pausedruns.go`, `Deps.RestorePaused`, the tick wiring | G2 |
| 7 | `lym tender held`, `Waiter.NotifyChanges` | G2 ("shows the reason") |
| 8 | `heldLine` prints `LymReason` | G2; it also changes the line of every other held process, which the change description states |
| 9 | `closeParkedRun` moved to `dobbysessions.go`, ratchet 1113→1106 | forced by 4 and the file-length rule |
| 10 | `overview.md`, tendercli and dobbyengine docs | forced by 4, 6 and 7 |
| 11 | The three claudeengine lines, their docs and tests | G3 |
| 12 | Tests: viewer rows, tmux flow, `TestParkedRuns` subtest, hold row, held flow | forced by 1, 4, 6 and 7 |
| 13 | Park-memory subtest folded into the first subtest | forced by 12 (test count rule); same assertion kept |

No change is unrequested scope.

**Decisions → changes**
- **G1:** 1 and 2. The existing `relevantWindow` paths cover attach and a reconciled own window that ends. One gap, S3. The Windows limit is disclosed.
- **G2:** 4 to 10. Gaps S1 and S2.
- **G3:** 11, complete. The launch, resume and open builders are the only production lines under `internal/` and `cmd/`. `tools/sandbox/suite.go:181` also starts claude, but it is a development harness outside the lym binary, so I raise nothing. The scribe-side change is correctly left out.

**Findings**

**S1 — MEDIUM, scope, `internal/dobbyengine/pausedruns.go:46`**
- **Summary:** a paused run missing from the first scheduling tick's listing never gets its window back, though the goal says each paused or held run does.
- **Evidence:**
  - `restorePausedRuns` clears `pausedRestoreOwed` after one pass and keeps only the slugs whose restore failed (`pausedruns.go:32-46`).
  - The run listing leaves out a run whose records do not read, "left out of this tick", and carries on (`internal/battencli/dobbyreads.go`, the `unreadableRunRecords.Fail` branch).
  - Such a run is listed again on a later tick, but by then nothing is owed.
- **Fix direction:** remember which slugs were settled since the fresh start, or keep the restore owed for runs first listed later that were already paused at the start. The test's `later` row pins the current behaviour.

**S2 — LOW, scope, `internal/dobbyengine/pausedruns.go:18`**
- **Summary:** a run that carries an operator's pause or hold while an adopt hold also stands at hub start is skipped for good, not until the adopt hold clears.
- **Evidence:**
  - `awaitsLift` returns false on `run.BoltHeld`, and the single shot at line 46 then drops the run.
  - The description's known limit covers "runs held by an adopt". It does not say that a run still under `lym tender pause --hold` after the adopt clears stays without a window.
- **Fix direction:** the same as S1, keeping the restore owed for such a run.

**S3 — MEDIUM, scope, `internal/reedengine/pausedwindow.go:109`**
- **Summary:** after a resume, a viewer on the `paused` window can end on the empty shell while a `--focus=false` agent is live, which is the state G1 rules out.
- **Evidence:**
  - The restore selects the paused window (`pausedwindow.go:109-113`), so the shell is the session's previous window.
  - `lym tender held` polls with a delay of up to 5 s (`internal/pauserecord/hold.go`, `holdPollCeiling`), so the window can outlive the lift.
  - A `KeepViewer` strand relaunched in that gap takes a viewer only from the shell window (`spawn.go:343`), so the viewer stays on `paused`.
  - When `held` exits, tmux picks the next window itself. The paused window is no own window, so `selectRelevantWindowIfCurrentLocked` (`reconcile.go:276`) never runs for it.
- **Not verified:** I did not drive this in tmux. That tmux falls back to the previous window, and that the relaunch lands inside the gap, are inferred.
- **Fix direction:** let a new agent window also take a viewer who stands on the window marked `@lym_paused`.

**Tool calls**
1. Searched `tools/`, `internal/` and `cmd/` for Claude launches: my context showed only the sandbox flags, not whether that tool starts claude.
2. Read the help-text cap and the size of the `shuttle run` help before and after: needed to tell whether moving the `--skill` paragraph was forced.
3. Read `relevantWindow`, its callers and the run listing in `dobbyreads.go`: my context lacked the fallback's body and how a run can be missing from a tick.

I created no throwaway repository.
