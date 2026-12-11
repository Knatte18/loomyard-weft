# One autonomy mail that fails to forward blocks the mailbox and lets the module go stale

`autonomy-mailbox-head-blocks` · Task · bug, orch, dobby · running · Code-Burler-Review

`internal/autonomyengine/mailbox.go:57-71`: the mailbox read handles messages in id order and returns the first handling error, so the whole read stays unread and is retried every tick with no bound. `forwardPost` fails for good when the post carries no fallback and no orch is recorded (`mailbox.go:162`) or when its forward file cannot be written. While the read fails, `Tick` (`mailbox.go:46-48`) never writes the tick record.

Every reply and post behind the failing message waits, and after the stale bound the module reads as down, so every run post falls back to the orch as at autonomy off without any notice.

Fix in one line: drop a message that fails permanently or after a bounded count, with a hub event, and abort the read only on a transient error.