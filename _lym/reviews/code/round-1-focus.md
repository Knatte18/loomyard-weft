---
round: 1
focus:
  - "internal/orchcli/watch.go relaunchAfterExit, with relaunchStrand and launchOrch in internal/orchcli/start.go: now that an exited session is resumed instead of cleared, trace what carries over for a session that exited in each watcher phase (mid-handoff, mid-clear, usage-limited, role reread owed) and settle whether ResetForFreshLaunch and the restart pointer leave the resumed session and the watcher in a consistent state."
  - "Every way a resume can fail or be refused after an exit (no transcript, a live session holder and its retry, a refusal found only after the start by the shuttle or the watcher's Fresh restart, a resumed session ending within exitRelaunchMinUptime): for each, settle whether the outcome matches the record's Idea bullets, whether the exit note still reaches the session, and whether the changed doc comments describe it truthfully."
  - "internal/orchcli/launchnote.go and its callers (startOrch, renewOrchAccount, restartForWatcher, resumeOrch): settle whether each caller's note reaches a resume prompt exactly when it should, and whether the tests would fail if a note not marked onResume leaked into a resume or if the exit note were dropped on either launch path."
  - "contracts/stencils/orch/orch-template-exit-relaunch.md, read together with the restart pointer it now follows on a resume and the start prompt it follows on a fresh launch: settle whether the joined prompt reads correctly and without conflicting instructions in both cases, for a beam's orch and the prime's."
  - "Descriptions of the exit relaunch and of resume-versus-fresh behaviour across internal/orchcli, internal/orchengine (doc.go, restart.go header and field comments) and the command help: settle whether any still states the old behaviour or no longer meets the repository's comment convention."
  - "The two commits, including the slug read moved into the watch command's closure in 380982a1e: settle whether the error behaviour of a failed beamSlug is unchanged and whether each commit message meets the repository's rules for what it changes."
---

Seed focus for round 1, drawn from the decision record's four Idea bullets and the shape of the diff.
No finding has been judged yet.
