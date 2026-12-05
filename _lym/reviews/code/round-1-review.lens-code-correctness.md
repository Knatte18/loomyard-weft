```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against a concrete input, including the failure of each call it makes.

**Functions and branches:**
- `runnerSession.StrandPresence` (`internal/orchcli/session.go:25-33`)
  - `Strands()` fails: returns `StrandDown` with the error, so the tick returns the error and acts on nothing. Correct.
  - Untracked guid: Down. Correct.
- `strandPresence` (`session.go:39-51`)
  - Live: Live.
  - Held or Retiring, with a dead pane: Down.
  - `DownPaneDead` or `DownStartShell`: Exited.
  - `DownPaneElsewhere`, `DownPaneUnlisted`, `DownPanePlacementUnread` or an empty cause on a non-live strand: Down.
  - All correct. Held and Retiring are checked before the cause, so a stop in progress never reads exited.
- `Watcher.tick` presence switch (`watcher.go:270-276`)
  - A presence error returns the error.
  - A presence that is not live goes to `strandNotLive`.
  - Correct. `strandNotLive` runs before `pauseTick` (`watcher.go:389`); see finding 2.
- `strandNotLive` (`restart.go:99-121`)
  - Down, or `restart`/`Exited` nil: saves "strand gone" and ends the watcher. Correct.
  - Exited on a beam another machine owns: `ownerTick` stops the strand and ends the watcher. If `Stop` fails, the error returns and the next tick retries. Correct.
  - Zero `LaunchedAt`: the guard is skipped and the orch relaunches once; the relaunch then sets `LaunchedAt`. Correct.
  - Uptime of 10s: ends the watcher with "session ended 10s after its launch…". Correct.
  - Uptime of exactly 1m: `<` is false, so it relaunches. Correct.
  - `LaunchedAt` in the future: the uptime is negative, so the watcher ends. Acceptable.
  - `Exited` fails: the watcher ends and the reason is saved. Correct.
  - `Exited` returns the persisted state because its restart was dropped (strand removed or replaced): logs "…is relaunched from its last handoff" with `strandGUID` set to the persisted strand, though nothing launched. See finding 1.
- `relaunchAfterExit` (`watch.go:192-203`)
  - Prime: the slug is empty, the note renders without the beam clause, and the orch relaunches fresh. Correct.
  - Beam: the slug is the worktree name. Correct.
  - `beamSlug` or `RenderExitRelaunchNote` fails, for example on a multi-line override: returns `asked` with the error, and the watcher ends with the reason saved. Correct, though it fails closed rather than relaunching without the note.
- `beamSlug` (`watch.go:55-63`)
  - `PrimeName` fails: the error propagates.
  - Prime: empty.
  - Beam: the worktree name.
  - Same results as the inlined code it replaced. Correct.
- `restartForWatcher` with `note` (`watch.go:211-234`)
  - `stopOrch` holds `start.lock` and removes the strand: the restart waits for the lock. The strand is then unlisted, so the restart is dropped and returns the persisted state. The next tick reads Down and ends the watcher. Correct.
  - A concurrent `lym beam start` rebinds the strand: `persisted.Strand` differs, so the restart is dropped. Correct.
- `relaunchOrch` and `relaunchStrand` with `note` (`start.go:830-900`)
  - Fresh: clears `SessionID`, so `launchOrch` takes `ChooseStartPrompt` and appends `"\n\n"+note`.
  - Creel: withdraw and release run before and after the launch (`start.go:299-329`, `362-373`).
  - `ResetForFreshLaunch` refreshes `LaunchedAt` to `time.Now()`.
  - Correct.
  - Not fresh: `resumeOrch` ignores `note`. Correct, since every caller that passes a note passes `fresh` true.
- `RenderExitRelaunchNote` and `fill` with `optional` (`prompt.go:184-193`, `229-237`)
  - Empty beam: `FillOptional` blanks the optional marker, so `{{if .beam}}` is false and the output is one line.
  - Beam "payments": both `{{.beam}}` occurrences fill.
  - Existing callers pass `nil` optional, which matches `Fill` (`stencil.go:20-22` calls `FillOptional(template, values, nil)`).
  - Correct.
- Watcher wiring (`watch.go:306-309`): Resume and Fresh pass `""`, and Exited is `c.relaunchAfterExit`. Correct.

**Findings:**

1. **LOW · design · `internal/orchengine/restart.go:113-120`**
   - **Summary:** When `restartForWatcher` drops the restart because the strand was replaced or removed (`watch.go:226-228`), `Exited` returns the persisted state with a nil error.
     `strandNotLive` then logs "the orch's session ended in its pane and is relaunched from its last handoff", naming the persisted strand as the new one, though nothing launched.
     The watcher's outcome is still right: the next tick follows the persisted strand or ends on Down. The Info log misreports what happened.
   - **Evidence:** `internal/orchcli/watch.go:226-228`, `internal/orchengine/restart.go:113-120`.

2. **LOW · design · `internal/orchengine/watcher.go:270-276`**
   - **Summary:** The exit relaunch runs before `pauseTick` (`watcher.go:389`), so an orch left during a live hub pause, such as a hibernate wait, is relaunched into the paused hub.
     The new session's `LaunchedAt` is after the entry's `PausedAt`, so `settledWithoutInterrupt` (`pause.go:184`) never interrupts it or records it in the entry.
     The fresh session runs unpaused until the pause lifts.
   - **Evidence:** `internal/orchengine/watcher.go:270-276`, `internal/orchengine/watcher.go:389`, `internal/orchengine/pause.go:184-186`.

**Tool calls:**
- Read `internal/stencil/stencil.go` lines 56-200 to confirm that optional markers inside an `{{if}}` branch pass the unfilled-marker checks. My context held only the head of `FillWith`.
- Grepped `saveFreshLaunch`, `withdrawFirst`, `Fill` and `pauseTick` to confirm the creel release and save on the relaunch path, that `Fill` matches `FillOptional` with nil, and where the pause tick runs against the presence check. My context lacked these definitions.

No throwaway repositories created.
