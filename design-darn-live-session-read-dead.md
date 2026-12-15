# A live darn session is read as dead (process-gone), so creel delivers it no mail

`darn-live-session-read-dead` · Task · bug, tender, creel, darn, loom, reed

Depends on: [`area-trial-lyt`](design-area-trial-lyt.md), [`peer-watch-release-docs`](design-peer-watch-release-docs.md), [`creel-inject-external-no-stamp`](design-creel-inject-external-no-stamp.md)

Imported from [issue #465](https://github.com/Knatte18/loomyard/issues/465).

**Seen:** A tented darn session waited idle at Darn-Write for an answer from its orch. `lym tender status` read it as state `dead`, cause `process-gone`, while `ps` showed its `claude` process and its `lym claude statusline` ran every minute. `lym reed list` read the strand as live. Two creel messages to it stayed posted and unread, `lym creel inject --wait` gave no outcome within 60 s, `lym tender revive` skipped it as dead, and `lym loom resume` answered that the run is already running. The run therefore had no way to take the answer.

**Workaround:** let the session reach its writer time limit, then resume the run. Not yet confirmed to work.

**Expected:** a session whose process lives reads as idle and gets its mail, or a session read as dead makes `lym loom resume` start a fresh one.