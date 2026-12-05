# A resumed orch session gets a short restart line, not the role again

When `lym orch start` resumes the orch's recorded session, the session keeps its context, yet it was handed the full start injection again.
That meant an order to read the role file and a skill-load turn, repeating what the context already holds on every restart.

A resumed orch now gets one short restart line and no skill-load turn.
A fresh launch, whether from the last handoff or the start stencil, keeps today's prompt and skill-load turn.

## What changes

- New stencil `orch-template-restart`, rendered by `RenderRestartPrompt` in `internal/orchengine/prompt.go`, replaces the reload pointer on a resume.
  The line says the session was resumed and keeps its context, role and skills, and tells it to continue.
  It names the role file and asks for a full reread only when the reread marker is set.
- `resumeOrch` in `internal/orchcli/start.go` sets `SkipSkillLoadTurn` on the resume spec, so shuttle loads no skills before the pointer.
- The reread marker is set in two cases:
  - A role file, the role or an on-demand file beside it, was modified after the recorded session's launch.
    `RoleFilesChangedSince` compares each file's modification time to `State.LaunchedAt`, and reports true when `LaunchedAt` is zero.
  - The recorded phase is `PhaseClearing`, `PhaseResuming` or `PhaseCompacting`, since a session left inside a clear cycle may have lost the role from its context.
    A handoff request precedes `/clear`, so a session left at that earlier point still holds the role.
- `RenderRoleFile` now leaves a file untouched when it already holds the rendered text.
  Without this, the render that runs on every relaunch would bump every role file's modification time and trigger a reread each time.
  `writeFilled` reports whether it wrote.
- Doc comments in `internal/orchengine/doc.go` and `internal/orchcli/start.go` describe the new order.

## What lym cannot change

The skill and tool listings a resumed session shows come from Claude Code itself.
lym cannot change those.
This change touches only what the orch start path types and loads on a resume: the pointer line and the skill-load turn.
It changes no SessionStart hook, and the description makes no claim about what a hook injects on a `resume` source.

## Design decisions

- The restart pointer is one line, because shuttle's `Send` refuses multi-line text; the stencil header says so.
- The cycle-phase test is conservative: it asks for a reread whenever the session may have lost the role, at the cost of tokens in that rare case.

## To check by hand

- `internal/orchcli/start.go`, `launchOrch`: a session resumed from inside a clear cycle always gets the reread, even when it did not lose the role.
  Check that the phase list is right, and that a session left at the handoff request needs no reread.
- `internal/orchcli/start.go`, `relaunchStrand`: `RenderRoleFile` runs first, then `RoleFilesChangedSince` compares file modification times to `State.LaunchedAt`.
  The reread notice has no state of its own: it exists only while a role file is newer than `State.LaunchedAt`.
  If the restart line is lost before the session reads it, the next restart asks for a reread only when `State.LaunchedAt` is still older than the changed file.
  Check which launch updates `State.LaunchedAt`, and that a lost line cannot drop a role change.
- Resume an orch by hand after editing a role template, and again with no change, and read the typed line each time.

## Merge danger

**Door:** two-way
**Blast radius:** orch
