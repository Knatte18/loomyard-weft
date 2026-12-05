---
round: 2
focus:
  - "internal/orchengine/watcher.go `Watcher.tick`, the auto-compaction detection branch and `startAutoReload`: settle whether a compaction detected while the creel hold is refused, the hub is paused or a usage limit holds the tick still leaves `State.RoleRereadOwed` set and saved, so a restart in that window names the role in the restart pointer."
  - "internal/orchengine/state.go `ResetForFreshLaunch` and its test in state_test.go: settle whether a test with literal values pins that the reset keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`."
  - "internal/orchcli/start.go `adoptStrand`: settle whether an adopt of a live strand, which moves `State.LaunchedAt` to the adopt time, leaves a role reread owed."
  - "internal/orchengine/watcher_compact.go `reloadAfterCompaction` and watcher_compact_test.go: settle whether a test fails when the call owing the role reread is removed."
  - "Comments and stencil text for `State.RoleRereadOwed` (state.go), the orchengine package doc (doc.go), `RenderRestartPrompt` (prompt.go) and contracts/stencils/orch/orch-template-restart.md: settle whether each names every way the owed reread is set and every way it is settled, including the session-start hook delivering the reload pointer and an earlier unread pointer."
---

Round 2 re-reads the committed diff over the same range; the entries above name the sites the first round found wanting.
