---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/orchcli/watch.go:305
    summary: A resume after an exit that the session refuses only at its first turn end restarts through OrchRestart.Fresh with launchNote{}, so the orch that ends up running never gets the exit note the board entry says still joins the restart prompt.
    fix: "Two choices for the run's parent. (a) Accept the gap: the summary already names it under Design decisions, and nothing in the code changes. (b) Carry the note on that path: the Fresh restart must know the session it replaces came from an exit relaunch that resumed. The watch command's closures in internal/orchcli/watch.go could keep that as a variable the `exited` closure sets when its relaunch resumed and the `relaunch(true)` closure consumes, passing launchNote{text: <exit note>} to restartForWatcher; that variable does not survive the watcher's re-exec onto a new binary (watcher.WatchBinary), so a durable form needs a new orchengine.State field, which ResetForFreshLaunch must then decide to keep or clear. Which form, and whether the gap is worth closing, is the parent's call."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:17
    summary: The change description says the watcher resolves the beam slug once at its start and passes it in, keeping git out of the relaunch path, but commit 380982a1e moved the slug read into the exited closure, so the slug is read at each relaunch after an exit.
    fix: "In _lym/landing/summary.md, the `internal/orchcli/watch.go` bullet under ## Changes: replace the two sentences starting \"The watcher resolves the beam slug once\" with: relaunchAfterExit takes the beam slug as a parameter; the watch command reads it when it relaunches an exited orch, so a watcher that finds another one running reads no worktree list, and the tier-0 harness can drive the relaunch."
---

### [MEDIUM] The exit note is dropped when the resumed session refuses the resume after it starts

**Location:** `internal/orchcli/watch.go:305` (the `relaunch(true)` closure), reached from `internal/orchengine/restart.go:59-81`.

**Issue:** `relaunchAfterExit` now resumes, and `launchOrch` falls back to a fresh launch carrying the note only when `StartSession` returns `ErrNoTranscript`.
A refusal the session shows only at its first turn end goes through `restartOnTurnEnd`, which runs `OrchRestart.Fresh`, and that closure passes `launchNote{}` (`watch.go:307`).
The orch then comes back fresh without the exit note.
Before this change every relaunch after an exit was fresh and carried the note.
The board entry's third Idea bullet says the exit note still joins the restart prompt, and its second says a refused resume launches fresh, so this path misses the note the entry asks for.
The summary names the gap as a design decision (`_lym/landing/summary.md:32-33`), but the decision record holds no ruling or added entry that accepts it.
Closing the gap needs state the watcher does not keep now, so it is filed as a decision for the parent.

### [MEDIUM] The change description misstates where the beam slug is read

**Location:** `_lym/landing/summary.md:17`

**Issue:** The `watch.go` bullet says the watcher resolves the slug once at its start and that this keeps git out of the relaunch path.
That was true of commit 7eef36fca.
Commit 380982a1e moved `c.beamSlug()` into the `exited` closure (`watch.go:310-317`), so the slug is read at each relaunch after an exit, and `fabricengine.PrimeName` runs on that path.
The code's error behaviour matches the base: a failed slug read returns the state and the error, and `strandNotLive` ends the watcher with `WatcherExit` set, as the old `relaunchAfterExit` did.
Only the description is wrong.

## Rejected

- Scope lens aside about `SkipSkillLoadTurn` on the resume (`start.go:939`): the board entry asks for the resume through `resumeOrch`, "as a beam start does", and that path skips the skill-load turn, so it is the behaviour the entry asks for.
- Scope lens F1 is a duplicate of correctness lens finding 1; it is merged into F1.

## Holistic notes

- Per phase, the resume after an exit leaves the state consistent. An exit mid-clear, mid-resume or mid-compaction makes `RenderRestartPromptFor` ask for a role reread. `ResetForFreshLaunch` records the abandoned phase and clears the pending handoff and the usage limit. A reread that is owed carries over, and the saved reread fields follow `namesRole`.
- A resumed session that ends within `exitRelaunchMinUptime` still ends the watcher, since `LaunchedAt` is the resume's time.
- Resume failures other than a missing transcript, such as a holder that is not registered, now end the watcher with "relaunch after the session ended failed". That matches "launches fresh only where a resume is refused, as `launchOrch` already does".
- The reconcile note from `startOrch` and the account relaunch's empty note never reach a resume prompt, because `forResume` returns nothing without `onResume`. No test pins this leak case. A missing test for a single non-critical case is no finding under the rubric.
- On a resume, the joined prompt is the restart pointer followed by the exit note. On a fresh launch, it is the start prompt followed by the exit note. Both read without conflict, for a beam's orch and for the prime's.
- The changed doc comments in `internal/orchcli`, `internal/orchengine/doc.go` and `restart.go` describe the new behaviour.
- The ratchet entry for `start.go` matches its 1041 lines.
- Commit 7eef36fca's `Root-Cause:` trailer names the defect the diff removes.
