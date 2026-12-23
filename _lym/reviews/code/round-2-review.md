---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "`restorePausedRuns` now restores each listed run whose `PausedSince` is before `d.started` and whose slug is not in `pausedSettled`, so an unlisted or adopt-held run is taken on a later tick and a re-exec starts with an empty map."
  - id: F2
    status: resolved
    answer: "`openOwnWindowLocked` also selects the new agent window when `viewerOnPausedWindowLocked` answers yes, and the comments name the paused window."
  - id: F3
    status: resolved
    answer: "`OpenPausedWindow` takes the viewer when no client is attached, so a session an earlier worktree's revival booted opens on the paused window."
  - id: F4
    status: resolved
    answer: "`Deps.RestorePaused` returns whether it restored anything, `restorePausedRun` passes on the answer of `OpenPausedWindow`, and the log line is written only when it is true."
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "The change description names both tests with their calls, and both pass on HEAD."
  - id: F7
    status: resolved
    answer: "Both refusals, the test literal and the two `ownwindow.go` comments are reworded."
  - id: F8
    status: resolved
    answer: "The comments of `Waiter.Notify` and `heldLine` now cover the later lines."
  - id: F9
    status: resolved
    answer: "`docs/overview.md` lists `lym tender held` and names the restore of a paused run as a second case that runs the Open-Window command again."
findings:
  - id: F1
    severity: LOW
    class: consistency
    carries: F5
    location: internal/shuttleengine/claudeengine/accountregistry.go:293
    summary: "The scribe section of `_lym/landing/summary.md` still says every Claude session lym starts has the reminder off, while the session `OperatorLaunch` builds for `lym claude run` and `lym claude login` keeps it."
    fix: "Change no code. Edit only the scribe section of `_lym/landing/summary.md`. Reword its heading sentence, `Scribe's session reminder is off in every Claude session lym starts.`, so it leaves out the operator's own sessions, for example `Scribe's session reminder is off in every agent session lym launches or resumes.` After the sentence on the launch, resume and open lines, add that `lym claude run` and `lym claude login` are left out, because those verbs start the operator's own session, which gets no skill list from lym, so scribe's reminder is still useful there. State this as a design decision and do not mention that it was ruled. The ruling on this finding reads: \"Accept the exception and change no code: the operator's own session, started by `lym claude run` or `lym claude login`, gets no skill list from lym and keeps scribe's reminder; the fixer only corrects the scribe section of `_lym/landing/summary.md`, its heading sentence included, to name those two verbs as left out and why.\""
---

One prior finding is still open, and no fix introduced a blocking defect.

### [LOW] The change description still claims every Claude session has the reminder off

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go:293`; the text to change is the scribe section of `_lym/landing/summary.md`, lines 22 to 25.

**Issue:** `OperatorLaunch` returns an environment holding only `CLAUDE_CONFIG_DIR`, and `startOperatorSession` in `internal/claudecli/machine.go` adds nothing to it.
The session of `lym claude run` and `lym claude login` therefore gets no `SCRIBE_NO_SESSION_REMINDER` from its launch.
The arbiter accepted that exception and asked for the description to name it.
The ruling's premise holds: `OperatorLaunch` passes the status line settings and the operator's own arguments, and no skill list.
The description was not corrected, and the fixer report gives this finding no disposition.

## Focus answers

- **Which paused runs are restored.**
  A run left out of one tick's listing, or held by an adopt on it, is not marked settled, so a later tick restores it.
  `Record.Covering` returns the oldest live entry, and `rewriteBoltHold` keeps an entry's pause time, so an operator's hold that outlives an adopt hold still reads as paused before the start.
  A re-exec starts with an empty `pausedSettled` and a later start time, so an owed restore stays owed.
  A failure is retried on each scheduling tick until it succeeds or the run no longer awaits its lift, as `doc.go` says.
  `OpenPausedWindow` starts no strand and returns before it opens anything when a strand has a live pane.
- **The restore subtest.**
  It asserts the exact list of restores: one for the held run, two for the failing one, one for the run listed late, and none for the other rows.
  Read against the code, a missing retry, a repeated restore or a dropped start-time condition each changes that list.
  I did not break the code to confirm it; the fixer report records red checks of the last two.
- **Where the viewer lands.**
  A session already booted by a revival has no client, so the paused window is selected.
  A retry after a failed window creation takes the same path.
  An agent that opens with `--focus=false`, or with follow off, takes a viewer who stands on the paused window.
- **The restore log line.**
  It is written only when `OpenPausedWindow` opened a window.
- **The scribe variable.**
  The code matches the ruling, and the change description does not; see the finding above.

## What was run

- The default tests of `internal/dobbyengine`, `internal/reedengine`, `internal/shuttlecli`, `internal/pauserecord`, `internal/battencli` and `internal/beamcli`: 4222 passed, 67 skipped, none failed.
- `TestWindowsAndLayout_RealTmux`: 43 passed, none failed.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: passed.
