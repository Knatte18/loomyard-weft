```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran a concrete case through each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

- `writeFilled`, file already holds the filled text: it returns `(false, nil)` and writes nothing. Correct.
- `writeFilled`, file missing: `ReadFile` fails, so it creates the directory, writes, and returns `(true, nil)`. Correct.
- `writeFilled`, unreadable file (an error other than not-exist): it falls through to the write, and a write failure comes back as an error with `written=false`. Correct.
- `writeFilled`, the fill fails: returns `(false, err)`. Correct.
- `RenderRoleFile`, first render: every file is written, so `changed=true`. Correct.
- `RenderRoleFile`, second render over current files: `changed=false`. Correct.
- `RenderRoleFile`, one on-demand file edited by hand: that file is rewritten, so `changed=true`. Correct.
- `RenderRoleFile`, a write fails partway: returns `(false, err)`, with some files already rewritten. The caller fails, so this is correct for this call; the next start is covered by finding 1.
- `renderFile`: it discards the `written` flag and returns the error unchanged. Correct.
- `RenderRestartPrompt(roleChanged=false)`: `role_changed=""`, so the `{{if}}` is false. `role_path` sits inside the branch but is non-empty, so the present-but-empty branch check (`internal/stencil/stencil.go:56`) does not trip. Renders the one line. Correct.
- `RenderRestartPrompt(roleChanged=true)`: renders the line naming the role path. Correct.
- `RenderRestartPrompt`, stencil read fails: the error names the stencil. Correct.
- `RenderRestartPrompt`, hub override spanning several lines: `fill` with `singleLine` refuses it. Correct.
- `resumeOrch`, first resume: the spec carries `SkipSkillLoadTurn=true`, so `claudeengine.Prepare` computes `loadsSkills=false` and the pointer rides the launch line. Correct.
- `resumeOrch`, `SessionHeldError` retry: it reuses the same spec, so `SkipSkillLoadTurn` stays true and only `TranscriptCopied` is set. Correct.
- `launchOrch`, `ErrNoTranscript` fallback: the fresh launch builds a new `orchSpec`, so `SkipSkillLoadTurn=false` and skills load. Correct.
- `launchOrch`, any other resume error: returns the error. Correct for this call; see finding 1 for the next start.
- `relaunchStrand`: `roleChanged` is computed after the strand is removed and before the launch. It is not correct across a failed launch (finding 1).
- `ResumeContext` and `watcher.renderRoleFile`: both discard the flag. Correct for their own pointers, which always name the role. They also use up the change for a later resume (finding 2).

**Findings**

1. **MEDIUM, design.** Location: `internal/orchcli/start.go:877-887` (`relaunchStrand`). A start whose resume fails after `RenderRoleFile` has written the role leaves no record that the session never read the change.
   - Case: the binary updates, then `lym beam start` runs. `RenderRoleFile` returns `true`, but `resumeOrch` fails, for example because an unregistered live process holds the session (`endOwnHolder`, `start.go:982-983`) or `StartSession` errors.
   - The start returns the error. The operator clears the cause and runs `lym beam start` again.
   - On that second start `RenderRoleFile` finds every file current and returns `false`. The resumed session gets the restart line with no reread, though it never saw the new role.
   - Evidence: `start.go:877` (render before launch), `start.go:885-886` (error return), `prompt.go:117-118` (`writeFilled` returns false over current text).

2. **MEDIUM, design.** Location: `contracts/stencils/orch/orch-template-restart.md:11` and `internal/orchengine/prompt.go:109-110`. "Changed since the session read it" is really "changed by this render", and any earlier render uses up the change.
   - The watcher renders the role in `startClearing` (`watcher.go:1189`) before it builds the resume pointer.
   - `startClearing` can still go to idle after that render (`watcher.go:1190-1194`, a resume stencil failure). The session can also be stopped before the pointer is typed.
   - A later resume then sees no change, though the session never read the new text.
   - Evidence: `watcher.go:1188-1199`, `watcher_compact.go:45-52`, `resumecontext.go:31-33`.

3. **MEDIUM, design.** Location: `internal/orchcli/start.go:919-923` (`launchOrch`). A session resumed partway through a clear cycle is told it "keeps its context, role and skills" though `/clear` wiped the role it read.
   - The watcher records the session id after `/clear` on every tick (`watcher.go:291`, `430-444`).
   - The reload after a clear loads skills first and types the role pointer last (`watcher.go:1287-1294`).
   - If the orch stops between the skills turn, which creates a transcript, and the pointer, the start resumes that session. It passes no role pointer, ignores `st.Phase`, and sets `SkipSkillLoadTurn`.
   - Before this diff, the reload pointer ordered the role read in that case.
   - Evidence: `start.go:919-923`, `state.go:490-499` (the phase is reset only after the launch), `doc.go:170-173` ("`/clear` loses them").

Tool calls:
- Read `stencil.FillOptional`/`FillWith` (`internal/stencil/stencil.go:26-66`): my context lacked how an empty optional `{{if}}` marker and a marker inside a branch are validated.

No throwaway repository created.
