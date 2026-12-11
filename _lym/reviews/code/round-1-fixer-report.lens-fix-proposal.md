```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1, F3, F4, F5) as the fix carried them out.

**1. MEDIUM: `internal/creelengine/machineinbound.go`, the new clash text "way forward: the sender posts the text anew, which gives it a new sending id" (F5)**

A new sending id does not make the re-post deliverable, and a second refusal can be silent.
- **Case:** the clash arises when a sender reuses ids, for example after its journal restarts the counter. This hub holds that sender's ids 1..N, so the fresh post takes the next low id and clashes again.
- **Silent drop:** the relay notices only once per episode. `internal/slackengine/bridgein.go:388` says "notice posts line in the channel once per episode of kind", and `deliver` keeps the episode through `r.passed(channelID, deliverRefusalKind)`. A second consecutive clash is therefore skipped with no notice.
- **What was lost:** the old text named when a delivery would succeed ("once that sender's ids pass %d"); the new text drops that.

**2. MEDIUM: `internal/creelengine/journal.go`, the `w.failed` refusal in `writeLine` and `rotate` (F3)**

After one failed cut, machine mail that arrives before a restart is lost for good rather than held.
- **Path:** `DeliverMachine` returns the `append` error. The daemon answers it as a refusal, which `IsDaemonRefusal` matches for any answered error (`client.go:85-93`). `bridgein.go:358-361` then moves the cursor past the message.
- **Silent drop:** only the first such message gets a notice, for the same once-per-episode reason as finding 1.
- **Cause:** the proposal makes the refusal permanent for the daemon's lifetime, so one lost message becomes every later one. Nothing ends the daemon or holds the relay's cursor.

**3. LOW: `internal/creelengine/journal.go`, "way forward: restart the creel daemon" (F3)**

The step has no named means. The only daemon verb I found in `internal/creelcli/cli.go` is `daemon --hub-path`, with no stop or restart, and a grep for "restart" in `doc.go`, `server.go` and `cli.go` shows no procedure. The daemon also keeps running and answering after the failure, so nothing restarts it on its own.

I found nothing against the F1 or F4 proposals. No throwaway repository was created.

Calls:
- grep of `writer.day`/`w.day` and the `IsDaemonRefusal` branch in `bridgein.go`: my context had neither every reader of the day field nor the current surrounding lines.
- grep of `IsDaemonRefusal`, the relay's `notice` and the daemon verbs: my context lacked all three definitions.
- grep for "restart": my context lacked any restart procedure.
