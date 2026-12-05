# A resumed orch gets a short restart line, not the role and skills again

When a start resumes the orch's recorded session after a reboot, a stop, a dead strand or an account move,
the session keeps its context.
It still got the full start injection: a first turn loading every skill of the orch role, then the reload pointer,
which orders a full reread of the role file.
Both repeat what the context already holds and spend tokens on every restart.

## What changes

- `resumeOrch` (`internal/orchcli/start.go`) sets `SkipSkillLoadTurn` on the resume spec,
  so the resumed session takes no skill-load turn and its pointer rides the launch line,
  as the shuttle's own crash resume and account relaunch already do.
- The resume types a new one-line stencil, `orch-template-restart`, rendered by `orchengine.RenderRestartPrompt`.
  It says the session was resumed and keeps its context, role and skills, and to continue its work.
- The line says what changed since only when something did:
  `RenderRoleFile` now reports whether it wrote any role file,
  leaving a file that already holds its text untouched.
  When the start's render changed a role file, as after a binary update, the line names the role file and asks for a reread.
- The autonomy and presence facts stay appended to the line, as on every other pointer,
  since either may have changed while the session was down and the session acts on both.

A fresh launch, a launch from the last handoff note, and the compaction and clear-cycle pointers are unchanged:
they still load the skills and point at the role.

## What stays outside this repository

Claude Code itself shows a resumed session some start text that this change cannot touch:
its skill and tool listings, the system prompt and appended system prompt it rebuilds at each launch,
and the `SessionStart` hooks of the operator's own plugins, which fire with source `resume` and may inject text of their own.
The `SessionStart` hook this repository installs only records the event for every source but `compact`,
so it adds nothing to a resumed session's context.

## Design decisions

- A new stencil, not an edit of `orch-template-reload`:
  the reload pointer still serves a compaction, after which the session does need the role again.
- Role change detection compares the rendered text with the file on disk,
  so a role the session never saw, such as one written for the first time, also counts as changed.
- A handoff note is not named on the restart line:
  a resumed session wrote its own notes, so a note is never news to it.

## Tests

- `TestStart_ResumesTheRecordedSession` asserts the restart pointer, the absent skill-load turn on a resume,
  the skill-load turn on both fresh launch kinds, and that the line names the role file only when the start's render changed it.
- `TestRenderRoleFile_ReportsWhetherItWroteAFile` pins the change report: a first render and a render over an edited file report a change, a render over current files none.
- The pointer one-line and multi-line-override tests cover the new stencil.

## Merge danger

**Door:** two-way
**Blast radius:** orch
