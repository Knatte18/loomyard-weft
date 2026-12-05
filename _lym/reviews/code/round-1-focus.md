---
round: 1
focus:
  - "internal/orchengine/restart.go `strandNotLive` and internal/orchcli/session.go `strandPresence`: does every way an orch session can end in its pane, and every other not-live state (held, retiring, removed, pane gone, tmux server down), map to the right presence, so Ctrl+C twice relaunches the prime's and a beam's orch alike while a deliberate stop, such as `lym beam stop` or `lym area stop`, still ends the watcher instead of relaunching?"
  - "`exitRelaunchMinUptime` guard: is `st.LaunchedAt` set and refreshed on every launch path, including the relaunch itself, so the one-minute guard cannot be bypassed by a stale or zero value or trip on a long-lived session, and a crash-looping session ends the watcher?"
  - "internal/orchcli/watch.go `relaunchAfterExit` and `restartForWatcher`: is the relaunch fresh from the last handoff under start.lock, does the note reach the launch prompt in internal/orchcli/start.go and internal/orchengine/prompt.go, and does `ownerTick` still run before the relaunch so a beam another machine owns is not relaunched?"
  - "Decision record's amended entry: the diff must relaunch a beam's orch too and must not stop the beam's dobby on orch exit. Does any path still stop a beam or its runs when the orch ends, and does the note tell the operator the beam's stop button and `lym area stop`, as the entry says?"
  - "contracts/stencils/orch/orch-template-exit-relaunch.md, `RenderExitRelaunchNote` and the stencil registry entry: does the one-line template render correctly for the prime (empty `{{.beam}}`) and for a beam, is the optional-marker `stencil.FillOptional` use correct, and do the stop-button wording and the claim about hubs running in no area bear out against the reedengine status-bar templates?"
  - "internal/reedengine/template_posix.yaml and template_windows.yaml stop button: is the beam group's stop button wired to `lym beam stop` behind a confirm, identical on both platforms, and covered by config_test.go?"
  - "Tests in internal/orchengine and internal/orchcli: do the changed watcher, watchloop and start tests keep asserting what their names say after the `StrandAlive` to `StrandPresence` change, and do the new tests pass the repository's test-economy rule rather than duplicating coverage or asserting static prose?"
  - "Repository rules: the doc.go changes in internal/orchcli and internal/orchengine, the filelength_test.go limit change, and any `Loosened-Check:` trailer owed for it."
---

Seed focus from the decision record and the committed diff over `1ea65bffe..HEAD`.
