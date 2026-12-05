---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/orchcli/start.go#launchOrch
    summary: A session resumed partway through a clear cycle is told it keeps its context, role and skills, though /clear wiped the role and the reload pointer never reached it
    fix: "In `launchOrch` (internal/orchcli/start.go), before calling `resumeOrch`, also ask for a reread when `st.Phase` is `orchengine.PhaseClearing`, `orchengine.PhaseResuming` or `orchengine.PhaseCompacting`, since the role may not be in the session's context then. Pass `roleChanged || inCycle` as the reread flag. `st` is loaded before the launch, and `ResetForFreshLaunch` (internal/orchengine/state.go:490) resets the phase only after `launchOrch` returns, so the old phase is still there to read. The stencil's conditional sentence then covers both causes. Reword it in contracts/stencils/orch/orch-template-restart.md to something like `Read {{.role_path}} in full again first: the orch role changed, or left your context, since you last read it.` Rename the marker and the parameter to match (for example `role_reread` / `reread`) in `RenderRestartPrompt`, `restartRoleChangedMarker`, the stencil header and the `launchOrch`/`resumeOrch` doc comments. Add a row to `TestStart_ResumesTheRecordedSession` that seeds `Phase: orchengine.PhaseResuming` with `roleCurrent: true` and expects the prompt to name the role file."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/start.go#relaunchStrand
    summary: The role-change report is used up by any earlier render the session never read, such as a failed start's render or a watcher render that aborted before its pointer, so a later resume skips the reread
    fix: "Measure the change against the session's launch instead of against this render. In internal/orchengine/prompt.go add one exported function, such as `RoleFilesChangedSince(path string, since time.Time) (bool, error)`, that stats `path` and each `orchrole.OnDemand` file beside it. It reports true when any file's modification time is after `since`, or when `since` is zero. In `relaunchStrand`, call `RenderRoleFile` and then pass `RoleFilesChangedSince(c.paths.RolePath, st.LaunchedAt)` as the flag. `writeFilled` already leaves unchanged files untouched, so a file's mtime moves only when its text changes. `State.LaunchedAt` is written only by `ResetForFreshLaunch` (state.go:492), which runs after a successful launch, so a failed start leaves it at the old launch. With that in place, `RenderRoleFile` no longer needs its bool return: revert it to `error` and update its callers (start.go:877, resumecontext.go:32, watcher.go:211, the prompt_test.go and start_test.go calls). Accepted over-ask: a watcher render that changed the role during a clear cycle the session did read still asks for a reread at the next resume, which happens only after a binary update. Correct the comments that say the marker is set when the role changed \"since the session read it\" so they state the launch-time comparison: the stencil header (orch-template-restart.md:5), `restartRoleChangedMarker` (prompt.go:177), the `RenderRestartPrompt` doc (prompt.go:180-182) and the `RenderRoleFile` doc (prompt.go:109-110). The start_test `roleCurrent` row must then seed `LaunchedAt` after its pre-render instead of relying on the render's report. Unverified: whether `saveSeedState` in start_test.go lets a row set `LaunchedAt`; I did not read it."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:28
    summary: The change description lists the appended system prompt among the parts outside this repository, but lym writes that file and names it on the resume line
    fix: "In `_lym/landing/summary.md`, section `## What stays outside this repository`, remove \"and appended system prompt\" from the list of what Claude Code shows that this change cannot touch. Add a sentence under `## What changes` or that section saying lym's own appended system prompt (`append-system-prompt.txt`, which `buildLaunchCmd` in internal/shuttleengine/claudeengine/command.go passes on launch and resume alike) is rebuilt as system prompt at each launch. It replaces the earlier one rather than adding to the context, so the change leaves it as it is."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/orchengine/prompt_test.go#TestRenderPointers_OneLineNamingTheirPaths
    summary: The new restart row asserts the word "resumed" from the stencil's static prose
    fix: "In `TestRenderPointers_OneLineNamingTheirPaths`, change the expected list of the `{\"restart\", ...}` row (the one rendering `RenderRestartPrompt(dir, testRolePath, false)`) from `[]string{\"resumed\"}` to `nil`, as the `compact focus` row has. The row still pins the one-line render."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/orchengine/prompt_test.go#TestRenderRoleFile_ReportsWhetherItWroteAFile
    summary: A narrow per-helper test whose first-render and current-files steps TestStart_ResumesTheRecordedSession already covers through its roleCurrent row
    fix: "Delete `TestRenderRoleFile_ReportsWhetherItWroteAFile`. If F2's fix keeps a change report, fold its one unique step into `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`: overwrite an on-demand file, render again and check that the report says changed. If F2's fix reverts `RenderRoleFile` to return only an error, the test goes with that bool and nothing needs folding."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/orchengine/prompt_test.go#TestRenderPointers_OneLineNamingTheirPaths
    summary: The added post-loop assertion that the restart pointer with an unchanged role names no role file repeats what TestStart_ResumesTheRecordedSession's roleCurrent row checks at the public surface
    fix: "Remove the `if got, err := RenderRestartPrompt(dir, testRolePath, false); err != nil || strings.Contains(got, testRolePath)` block after the loop in `TestRenderPointers_OneLineNamingTheirPaths`. `TestStart_ResumesTheRecordedSession` asserts `strings.Contains(launched.Prompt, RolePath) == c.roleCurrent`. Unverified: that the start test still fails once the marker branch is broken; I did not run it."
---

## Findings

### [MEDIUM] A resume partway through a clear cycle skips the role

**Location:** `internal/orchcli/start.go:919` (`launchOrch`)

**Issue:**
The watcher records the post-`/clear` session id on every tick (`watcher.go:291`, `recordSessionID`).
After `/clear`, the reload sequence loads the skills in a turn of their own and types the role pointer last (`watcher.go:1287-1330`).
If the orch stops between that skills turn and the pointer, the session has a transcript, so the start resumes it.
Before this change, the reload pointer ordered a full read of the role here.
Now the session gets "keeps its context, role and skills", although `/clear` wiped the role (orchengine `doc.go:170-171`).
`launchOrch` holds `st.Phase` and ignores it.
`code-correctness` raised the same case.

### [MEDIUM] The role-change report is used up by renders the session never read

**Location:** `internal/orchcli/start.go:877` (`relaunchStrand`)

**Issue:**
`RenderRoleFile` reports only whether this one render wrote a file.
Two paths write the new role without the session ever reading it:
- a start whose resume fails after the render, for example an unregistered holder at `start.go:982`;
- a watcher `startClearing` that renders and then goes idle on a stencil failure (`watcher.go:1188-1194`).
The next start then finds every file current and types the restart line with no reread.
The stencil header and the doc comments say the marker means "changed since the session read it", which is not what the code measures.
This merges `code-correctness` findings 1 and 2 with the comment-wording finding of `code-affected-set`.

### [LOW] The change description misattributes the appended system prompt

**Location:** `_lym/landing/summary.md:28`

**Issue:**
The description says the appended system prompt is outside the repository.
`claudeengine/doc.go:427-433` and `command.go:370-371` show that lym writes `append-system-prompt.txt` and names it on both the launch line and the resume line.
It does not repeat context, but it is lym's, and the Goal asks the change to say which part lym cannot change.

### [LOW] The restart row asserts static stencil prose

**Location:** `internal/orchengine/prompt_test.go`, in `TestRenderPointers_OneLineNamingTheirPaths`

**Issue:**
The row asserts `[]string{"resumed"}`, a word from the stencil's own prose.
The test-economy bullet forbids a new assertion on a stencil's static prose.

### [LOW] Narrow per-helper test for the change report

**Location:** `internal/orchengine/prompt_test.go`, `TestRenderRoleFile_ReportsWhetherItWroteAFile`

**Issue:**
`TestStart_ResumesTheRecordedSession` already covers the first-render step and the current-files step through its `roleCurrent` row and the default resume rows.
Only the step that edits an on-demand file is unique.

### [LOW] Redundant assertion that the unchanged-role pointer names no role file

**Location:** `internal/orchengine/prompt_test.go`, the post-loop block of `TestRenderPointers_OneLineNamingTheirPaths`

**Issue:**
`TestStart_ResumesTheRecordedSession` already asserts this behaviour at the public surface.

## Verdicts on the focus entries

- **Scope against the Goal:** lym's own SessionStart hook injects nothing on `resume`. `nonCompactionMatcher` only records the event, and only the `compact` entry runs `ContextAfterCompaction` (`claudeengine/settings.go:87-91, 513-522`).
  The lym-side resume injection was the typed reload pointer and the skill-load turn, and the diff replaces both.
  The description says which part lym cannot change, with one misattribution (F3).
- **`SkipSkillLoadTurn`:** `claudeengine.Prepare` reads it (`claudeengine.go:270`).
  The `SessionHeldError` retry reuses the same spec, so the flag holds there too.
  The `ErrNoTranscript` fallback builds a fresh `orchSpec`, so fresh launches still load the skills.
  Not a defect.
- **`writeFilled` and `RenderRoleFile`:** skipping the write of an unchanged file keeps every `renderFile` caller correct.
  A file edited by hand is rewritten and reported as changed.
  A render that overlaps another is still atomic.
  What the change report means is wrong (F2).
- **Callers:** `ResumeContext` and the watcher discard the flag correctly, since their pointers always name the role.
  `RenderReloadPrompt` keeps live callers (`watcher.go:1261`, `resumecontext.go:38`).
- **The stencil:** it renders to one line in both marker states, and the pointer tests cover both.
  It is registered in `stencils.go`, and no other stencil list needs updating.
  Its header wording is in F2.
- **What changed since:** the line names only a role change.
  It names no handoff note, and the description argues that the resumed session wrote its notes itself.
  The Goal says "if anything, such as", so that is not a defect.
  The autonomy and presence facts stay on the line through `WithLaunchFacts`.
- **Tests:** the new assertions check what their names say.
  The test-economy findings are F4, F5 and F6.

## Rejected

- `code-tests` NIT, a tautological prefix check in `TestStart_ResumesTheRecordedSession`: the expected pointer was already built by calling the render under test before this diff, and the diff only swaps the render function. It also adds independent checks of the role path and of `SkipSkillLoadTurn`, and `prompt_test.go` pins the render itself.
