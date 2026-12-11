```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I ran each changed function and branch with concrete inputs. Most paths are correct. One failure path drops the exit note.

**Cases run:**
- **`relaunchAfterExit`, `SessionID` set, resume starts:** `restartForWatcher(fresh=false)` → `relaunchOrch` → `relaunchStrand` keeps the `SessionID` → `launchOrch` → `resumeOrch(note.forResume()=note)`. The restart pointer gets the exit note, `SourceResume` is returned, and `ResetForFreshLaunch` keeps the `SessionID`, which the resumed one then overwrites. Correct.
- **`relaunchAfterExit`, resume returns `ErrNoTranscript`:** it launches fresh from `ChooseStartPrompt` with `note.text` joined. The abandoned session goes into the warnings, which only `relaunchOrch` logs. Correct.
- **`relaunchAfterExit`, `SessionID` empty** (an adopted strand that no tick has read yet): fresh launch with the note. Correct.
- **`relaunchAfterExit`, `RenderExitRelaunchNote` fails:** returns `asked` and the error, and the watcher ends with `WatcherExit` set (`restart.go:167-172`). Same as base. Correct.
- **`relaunchAfterExit`, resume held by this worktree's registered orch:** `endOwnHolder` ends it, then it resumes once more with the same spec and note. Correct.
- **`relaunchAfterExit`, resume held by an unregistered process, or any other resume error:** the error propagates and the watcher ends with "relaunch after the session ended failed". The old fresh relaunch could not fail this way. This matches the record's "launches fresh only where a resume is refused, as `launchOrch` already does". Correct by the record.
- **Exit mid-handoff, mid-clear or mid-compaction:** `RenderRestartPromptFor` asks for a role reread because the phase is in a cycle (`prompt.go:324`). `ResetForFreshLaunch` records the abandoned phase, clears `PendingHandoff`/`PendingResume` and leaves the phase idle. The resumed `SessionID` is the one `recordSessionID` last read (`watcher.go:440-456`). Consistent.
- **Usage-limited exit:** `ResetForFreshLaunch` clears `UsageLimitAt`, and the resume stays on the account `st.RunDir` names. Consistent.
- **Role reread owed:** `RoleRereadOwed` makes `reread` true, and `relaunchStrand` saves `RoleRereadOwed=RoleRereadOnLaunch=namesRole`. Consistent.
- **Resumed session ends within `exitRelaunchMinUptime`:** `LaunchedAt` is the resume's time, so the guard ends the watcher. The guard is unchanged. Correct.
- **Exit closure in `watch.go`, `beamSlug` fails:** the closure returns `st` and the error, and `strandNotLive` ends the watcher with `WatcherExit` set. At the base, `relaunchAfterExit` called `beamSlug` itself and returned the same error. Unchanged. Correct.
- **`startOrch`:** passes `launchNote{text: note}`. The resume gets "" and a fresh launch gets the note, the same as the old code, whose `resumeOrch` took no note. Correct.
- **`renewOrchAccount`:** `launchNote{}` joins nothing either way. Unchanged. Correct.
- **`relaunch(fresh)` closures:** `launchNote{}`. Unchanged. Correct.
- **`joinNote`:** an empty note returns the prompt as it is; a non-empty note gives `prompt + "\n\n" + note`, matching the old inline code. Correct.
- **`forResume`:** with `onResume` false it returns ""; with `onResume` true it returns the text; the zero value returns "". Correct.
- **Resume that starts but that the session refuses at its first turn end:** `restartOnTurnEnd` → `OrchRestart.Fresh` → `restartForWatcher(st, true, launchNote{})`. The fresh session gets no exit note. **Not correct:** see finding 1.

**Findings**

1. MEDIUM, design. Location: `internal/orchcli/watch.go:202` (`relaunchAfterExit`), with `internal/orchcli/watch.go:305-309` and `internal/orchengine/restart.go:59-81`.
   - **Summary:** when a resume after an exit is refused only once it has started, the watcher's `Fresh` restart carries `launchNote{}`, so the exit note never reaches the orch that ends up running.
   - **Why it matters:** the record's Idea bullet says the exit note "still joins the restart prompt". Before this change every exit relaunch was fresh and always carried the note. Now this path, a session that refuses the resume at its first turn end, silently drops it. The summary's Design decisions section admits this ("That restart carries no exit note"), but the record does not license it.
   - **Evidence:** `watch.go:307` `c.restartForWatcher(st, fresh, launchNote{})`; `restart.go:60,72,81` (`run = w.restart.Fresh` when `RefusedResume` says so); decision record Goal, Idea bullet 3.

Throwaway repositories: none created.

Tool calls:
- `grep` for `SessionID =` in `internal/orchengine`: to find where the watcher updates the recorded session id, which decides which session a mid-clear exit resumes. The manifest did not cover the watcher's session-id writer.
- `Read` of `internal/orchengine/watcher.go:430-464` (`recordSessionID`): to confirm the recorded id follows the live session on each tick. Not in the manifest.
