```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each hunk of the diff to the Goal points of the decision record and checked whether every Goal point is built.

**Decisions.** These are the Goal points under `## Goal`. The record has no `Added after Discussion` entries.
- **D-a:** The start guard accepts a shared link that points at its shared entry. Any other writable or redirectable trusted path still refuses the start. Tenter gets no change.
- **D-b:** Before each tented start, lym checks each shared link and refuses the start when one is wrong.
- **D-c:** After each tented session ends, lym checks the links again. A removed, replaced or retargeted link is put back. lym reports it with a log line and a creel mail to the orch, naming the session, the link and what stood there.
- **D-d:** The remaining host-session window is accepted, so nothing needs building.
- **Tests:** T1, a changed link is restored and reported. T2, a start with a wrong link is refused. T3, any other writable trusted path still refuses the start.

**Per change:**
- **C1, plumbing.** `GuardedLink` type, `Launch.GuardedLinks`, `RunState.GuardedLinks`, and the record writes in `run.go`, `relaunch.go` and `accountrelaunch.go`. Traces to D-a, D-b and D-c.
- **C2, the engine names the links.** `accountGuardedLinks`, and its wiring into `Prepare` and `OpenLaunch`. Traces to D-a and D-b. It also names shared entries the account lacks, which no Goal point asks for (finding S1).
- **C3, the start check.** `checkGuardedLinks` and `pathsBehindLinks` in `checkSessionStart`, and the two restart callers in `tentingrestart.go`. Traces to D-a and D-b.
- **C4, the repair.** `repairGuardedLinks` and `repairRecordedLinks`, called from `finalize` and `stopRecorded`. Traces to D-c.
- **C5, doc text.** Both `doc.go` edits. Forced by C3 and C4.
- **C6, line-count edits.** The `run.go` empty comment line and the joined declaration in `wait.go`. Forced by the file-length ratchet: the files sit at their entries, 1852 and 2155 lines, and the counts are unchanged. Traced as forced; whether they are acceptable is the handler's call.
- **C7, tests.** `accountlinks_test.go` builds T1, T2 and T3. The `settings_test.go` edit pins C2, so it is forced.

**Per decision:**
- **D-a:** C1, C2, C3 and C7. Tenter is unchanged, as asked.
- **D-b:** C2 and C3. A revived strand's start is not covered (finding S3).
- **D-c:** C4. Only partly built (findings S2 and S3).
- **D-d:** none needed; C5 states it.

**Findings**

1. **S2: the creel mail is missing when the stop verb ends the session.**
   - Severity MEDIUM, class scope, at `internal/shuttleengine/stop.go:229-231` and `internal/shuttleengine/accountlinks.go:123-129`.
   - D-c asks for a creel mail to the orch for every repair. The repair reports through `r.notifier`, which is set only in the loom, batten, burler and webster runners (`SetNotifier` grep: `loomcli/wiring.go:718`, `battencli/drive.go:558`, `burlercli/wiring.go:155`, `webstercli/wiring.go:215`).
   - The stop verb's runners set no notifier: `reedcli/tented.go:138`, `orchcli/tented.go:83`, `strandbroker/handlereffects.go:60`, and the dobby and beamcli `StopStrand` callers.
   - On those paths `repairGuardedLinks` logs and then hits `continue` at the nil-notifier check, so the orch gets no mail.
   - `AStoppedSessionsReplacedFileIsPutBack` hides this because it sets a notifier by hand on the fixture runner.

2. **S3: the end-repair is not built for opened sessions, and the start check is not built for revived strands.**
   - Severity MEDIUM, class scope, at `internal/shuttleengine/open.go:200-209` and the revival block in `internal/shuttleengine/tenter.go:~430-436`.
   - Opened sessions: `OpenLaunch` now returns `GuardedLinks` (`claudeengine/command.go:518,588`), so an opened tented session gets the start check. But `Open` writes no `RunState`, only an `openRecord` holding the strand GUID. When that session ends, nothing repairs or reports the links, though D-c covers "each tented session".
   - Revived strands: a revival starts tented through `outsideTentGuards`, never `checkSessionStart`, so a wrong link is not refused. D-b says "each tented start".
   - The change description admits both gaps as design choices ("Both are left as they were"). The opened-session half of that claim is wrong: the start check now runs on that path.
   - The other lenses own the "each session end" paths that skip the repair (an early return from `finalize`, the brokered stop, a relaunch that overwrites `Tented`). I note them here only to say D-c is not fully covered.

3. **S1: guarding links the account never had adds a refusal and a write that no Goal point asks for.**
   - Severity LOW, class scope, at `internal/shuttleengine/claudeengine/accountregistry.go:290-300` (the `!isLink` / `fs.ErrNotExist` branch).
   - `accountGuardedLinks` also names shared entries the account directory lacks.
   - This refuses a tented start on an account registered before `~/.claude` held that entry. For a lacking `CLAUDE.md`, `accountGuardedPaths` never listed it, so such a start was not refused before this change.
   - At session end, `repairGuardedLink` creates a link the account never held.
   - D-b and D-c speak of "the shared entries lym makes" and of putting a link "back", neither of which covers creating one. The description states this as its own design decision, not as a recorded ruling.

**Tool calls:** none. I made no throwaway repositories.
