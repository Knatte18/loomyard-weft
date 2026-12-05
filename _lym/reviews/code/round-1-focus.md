---
round: 1
focus:
  - "internal/orchengine/watcher.go tick: settleLaunchReread runs on every `lastTurnEnd`, whatever the phase. Settle whether a turn end during a clear, resume or compaction cycle, or one that is not the answer to the pointer, can clear a launch-handed reread (`RoleRereadOnLaunch`) before the session read the pointer."
  - "internal/orchengine/state.go settleLaunchReread: judge whether `turnEnd.At.After(st.LaunchedAt)` really separates the launch's pointer turn from the skill-load turn, and whether a turn end already read before the launch can be counted again."
  - "internal/orchcli/start.go launchOrch and resumeOrch: settle whether `namesRole` and `reread` match what each launched pointer really says, on the resume path, the held-holder second start, the failed-resume fallback to a fresh prompt, and a fresh launch with a handoff or start stencil."
  - "Every other place that writes State after a launch, adopt, bind or reset (grep for `ResetForFreshLaunch`, `LaunchedAt` and `saveFreshLaunch`): settle whether `RoleRereadOwed` and `RoleRereadOnLaunch` survive or reset correctly there, and whether an old state file lacking the fields reads as no reread owed without losing a reread the old logic would have asked for."
  - "internal/orchengine/watcher.go typeReloadStep and tickResuming, watcher_compact.go reloadAfterCompaction: settle whether each exit of the reload sequence (hook delivery, pointer turn end, timeout, withdrawal, render failure) leaves the owed flag right, and whether `oweRoleReread` in `startAutoReload` runs before a hold check or early return that skips the reload."
  - "The phase list in RenderRestartPromptFor against the clear cycle's steps (the record's second idea): settle whether the diff checks the edges of `PhaseClearing`, `PhaseResuming` and `PhaseCompacting`, the handoff-request phase, and phases that follow an abort, and whether anything the record asks for is left undone or changed beyond it."
  - "The record asks to check which launch updates `State.LaunchedAt`; settle whether the diff's answer covers a config-driven role change (the role files follow the worktree's config and move in time only when their text changes) as well as a lost pointer."
  - "Commit message claims against the diff, including the `Root-Cause:` trailer, the claim that start.go and watcher.go length entries drop (cmd/lym/filelength_test.go), and the docs: orchengine/doc.go and any spec or doc that describes the restart pointer or State fields."
  - "Test economy in watcher_test.go and start_test.go: settle whether `TestWatcher_LaunchRereadSettlesOnlyWhenTheLaunchedSessionAnswers` and the changed assertions overlap existing tests, and whether the start-side behavior (a launch naming the role sets both fields) has a test that would catch its break."
---

Seed focus for round 1, drawn from the board entry under the decision record's `## Goal` and the committed diff.
