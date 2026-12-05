---
round: 1
focus:
  - "Scope against the Goal: it asks that a SessionStart with source `resume` make lym's hooks inject nothing the session already read, and that `startup`, `clear` and `compact` keep today's injection. The diff changes only orch's typed prompt (`internal/orchcli/start.go`, `internal/orchengine/prompt.go`) and sets `SkipSkillLoadTurn`. Settle whether any SessionStart hook injection on a resume source is left unchanged, and whether the change description says which part lym cannot change."
  - "`spec.SkipSkillLoadTurn` in `resumeOrch`: find where `internal/shuttleengine` reads it, and settle whether it skips the skill-load turn for every resume path, including the `SessionHeldError` retry, and leaves fresh launches loading skills."
  - "`writeFilled` and `RenderRoleFile` in `internal/orchengine/prompt.go`: settle whether skipping the write of an unchanged file keeps every caller correct (the `renderFile` callers, concurrent renders, a file edited by hand), and whether `roleChanged` is false only when no role file differs."
  - "`relaunchStrand` and the other `launchOrch` and `RenderRoleFile` callers, including `internal/orchengine/watcher.go` and `resumecontext.go`: settle whether each caller handles the new return value correctly, and whether `RenderReloadPrompt` still has a live caller or is left dead."
  - "`contracts/stencils/orch/orch-template-restart.md` and its `stencils.go` registration: settle whether the stencil renders to one line in both marker states and matches the repository's stencil conventions and any docs a new stencil must update."
  - "The Goal asks for a line saying what changed since, such as a new handoff note: settle whether the restart pointer carries any change beyond the role, and whether the autonomy and presence facts stay on the line."
  - "Tests in `internal/orchcli/start_test.go` and `internal/orchengine/prompt_test.go`: settle whether the new and changed assertions check the behaviour their names state, and apply the test-economy bullet to `TestRenderRoleFile_ReportsWhetherItWroteAFile` and the added pointer cases."
---

Seed focus for round 1, set from the decision record's Goal and the committed diff of `7fae117ee`.
