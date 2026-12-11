# The orch watcher loses a usage limit when the tick that read it fails to save

`orch-usage-limit-lost-on-save` · Task · bug, orch · starting · Worktree-Create

`internal/orchengine/watcher.go:343` advances `w.cursor` in memory before the state save at `:370-373`, and `recordUsageLimit` at `:368` runs only on the tick that read the turn end. When that save fails, the next tick reloads the state from disk without the limit and never reads the turn end again.

`UsageLimitAt` stays zero, so the watcher neither holds creel deliveries nor types the wake line at the limit's end, and it may start a cycle into a session that cannot answer.

Fix in one line: commit the cursor only after the save succeeds.