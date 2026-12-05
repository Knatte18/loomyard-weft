---
round: 2
focus:
  - "internal/orchcli/start.go `launchOrch`, before it calls `resumeOrch`: settle whether a session resumed while the saved orch state's phase is clearing, resuming or compacting still gets a restart line that orders a full reread of the role, given that `/clear` wipes the role from context and the reload pointer may never have reached the session."
  - "internal/orchcli/start.go `relaunchStrand`, the role-changed flag passed to the restart pointer: settle whether a role file rewritten by a render the session never read, such as a start whose resume fails after the render or a watcher clear-cycle render that goes idle on a stencil failure, still makes the next resume order a reread of the role."
  - "contracts/stencils/orch/orch-template-restart.md, the `restartRoleChangedMarker` and `RenderRestartPrompt` doc comments in internal/orchengine/prompt.go, and the `RenderRoleFile` doc: settle whether each states what the code measures, not a claim of change since the session read the role."
  - "_lym/landing/summary.md, section `## What stays outside this repository`: settle whether each part it lists as outside the repository is one lym cannot change, checked against `buildLaunchCmd` in internal/shuttleengine/claudeengine/command.go, which passes lym's `append-system-prompt.txt` on launch and resume alike."
  - "internal/orchengine/prompt_test.go and internal/orchcli/start_test.go: settle whether any test the diff adds or changes asserts static stencil prose, repeats what `TestStart_ResumesTheRecordedSession` checks at the public surface, or tests a helper that test already covers."
---

Questions only; each entry names where to look and what to settle.
