```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran every function and branch the diff adds or changes against one concrete case. I also ran the session paths the new mark rides through.

**Per function or branch, the case I ran, and the verdict**

- **`launchNote.exitRelaunch` field.** Zero value `launchNote{}` gives `exitRelaunch` false, and `forResume` is unchanged. Correct.
- **`relaunchStrand` setting `next.ExitRelaunch = note.exitRelaunch`.**
  - The `startOrch` relaunch uses `launchNote{text: note}`: the mark is cleared. Correct.
  - `renewOrchAccount` uses `launchNote{}`: the mark is cleared, even when the orch resumes the same exit-relaunched conversation. A usage-limit resume through the watcher keeps the mark, so the two resumes treat the same conversation differently. If `beam start` renews an exit-relaunched orch and that resume is refused at its first turn end, the fresh restart has no note. That is outside the goal's path, so it is noted only, not filed.
  - A launch that fails returns before `next` is built, so the state is untouched. Correct.
  - When `saveFreshLaunch` fails, the error is returned as before. Correct.
- **`adoptStrand` clearing the mark.** I bound another run's strand with `ExitRelaunch` true: it saves false. Correct.
- **`relaunchAfterExit`.**
  - `RenderExitRelaunchNote` failing returns `asked` and the error, and the watcher records `WatcherExit`. Correct.
  - On success the note goes to both resume and fresh with `exitRelaunch` set, and the mark is saved true. Correct.
- **`restartExitRelaunched` with `fresh` true.** `relaunchStrand` clears `SessionID`. `launchOrch` takes the fresh path and joins `note.text`, and the mark is saved true. Correct.
- **`restartExitRelaunched` with `fresh` false.**
  - The resume succeeds: `forResume` gives `""`, so the prompt has no note, and the mark is kept. Correct only when the resumed conversation holds the note; see finding 1.
  - The resume fails with `ErrNoTranscript`: it falls back to a fresh launch with `note.text` joined, and the mark is kept. Correct.
  - Rendering fails: see finding 2.
- **`relaunch` closure.**
  - `st.ExitRelaunch` false: the restart runs exactly as before. Correct.
  - `st.ExitRelaunch` true and `beamSlug` (which calls `PrimeName`) fails: it returns `st` and the error, so `restartOnTurnEnd` or `restartOnTentingChange` ends the watcher; see finding 2.
- **`restartForWatcher` drop path.** The strand was replaced, so the persisted state is returned with the mark untouched, and the watcher sees `next.Strand == st.Strand`. Correct.
- **`ResetForFreshLaunch` keeping `ExitRelaunch`.** Every launcher sets the field after the reset, and `resetForOtherStrand` (`watcher.go:852`) keeps the same strand and session, so keeping the mark there is right. Correct.
- **Watcher `recordSessionID` (`watcher.go:450-455`).** After a refresh or distill gives the same strand a new session id, `SessionID` is replaced and `ExitRelaunch` stays true; see finding 1.

**Findings**

1. **MEDIUM, design.** The mark outlives the session it describes: after a handoff cycle the post-handoff session still carries `ExitRelaunch`.
   - Location: `internal/orchcli/watch.go` (`restartExitRelaunched`) and `internal/orchengine/state.go:99-104`.
   - Evidence: `internal/orchengine/watcher.go:450-455` (`recordSessionID` swaps `SessionID` and leaves the mark), and the comment in `start.go` `renewOrchAccount`: "A refresh or distill gives the same process a new session, which only the orch state records."
   - The post-handoff session started from the handoff pointer and never received the exit note. A later usage-limit or tenting `Resume` goes through `restartExitRelaunched` with no note, because of the claim "the resumed conversation already holds it", which is false for that conversation.
   - The field comment says the mark is "true when the session Strand runs was launched with the exit note", which is also false then.
   - Every later fresh restart of that strand keeps re-adding the note, cycle after cycle, until a `beam start` or adopt clears it.
   - Fix: clear the mark when the watcher records a new session id for the strand, or when a handoff cycle completes. Otherwise make the resume carry the note (`onResume: true`) and correct both comments.
2. **LOW, design.** A marked `Resume`, which never uses the note, now fails when `beamSlug` or `RenderExitRelaunchNote` fails, and the failure ends the watcher.
   - Location: `internal/orchcli/watch.go`, the `relaunch` closure and `restartExitRelaunched`.
   - Evidence: in `watch.go` `restartExitRelaunched`, the render error returns before `restartForWatcher`, and the `launchNote` lacks `onResume`, so `forResume()` drops the text. `restart.go` `restartOnTurnEnd` and `restartOnTentingChange` end the watcher on any error.
   - Before this change, a usage-limit or tenting resume of the same session had neither dependency.
   - A fresh restart likewise ends the watcher when it could have launched without the note.
   - Fix: read the slug and render the note only for a fresh launch or the no-transcript fallback. Otherwise log the failure and restart without the note.

**Tool calls**

- `sed watcher.go:436-460, 790-820`: my context had only the line numbers of the `SessionID` write and the reset at line 852, not the code around them, so I read `recordSessionID` and what calls the reset at 852.

I created no throwaway repositories.
