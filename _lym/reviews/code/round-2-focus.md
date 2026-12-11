---
round: 2
focus:
  - "internal/autonomyengine/mailbox.go readMailbox/handleMessage/dropFailedMessage: when a message is dropped and a later message in the same read fails so the read is released unacknowledged, does the next read skip the dropped message, or does it handle it again (a second drop hub event, or a send after the event said it was dropped)? Is the skip state pruned once the read is acknowledged, and does a test drive a drop followed by a later failure in the same read?"
  - "internal/autonomyengine/mailbox.go dropFailedMessage: on a drop, is the asker's wait ended - a dropped orch reply's Forwards entry settled so its original is no longer marked held, and a dropped question settled unanswered through creel - and is a settle failure surfaced so the drop is retried?"
  - "internal/autonomyengine/mailbox.go maxMessageAttempts and the relay record's attempt count: is the bound counted per read or per message? With N messages failing under one shared cause (e.g. an unwritable forwards directory), how many reads pass before the read is acknowledged, and does that stay under StaleAfter (internal/autonomyengine paths.go) at the dobby's idle cadence?"
  - "internal/autonomyengine/mailbox.go: which errors drop a message on its first failure instead of counting against the bound? creelengine client.go maps every daemon-side !resp.OK to a refusal, and beamcli/dobbyautonomy.go's Orch seam answers not recorded when orchroute.From fails; is a transient fault of either kind dropped at once?"
  - "Cadence claims in the maxMessageAttempts comment, the doc.go paragraph, paths.go's StaleAfter comment and _lym/landing/summary.md: do they match loop.go's wait of max(min(2*wait, idleCeiling), probe, wakeFloor), including notice_probe_s above one minute and one-second gaps after a wake?"
  - "internal/autonomyengine/mailbox.go forwardPost and module.go send: when addForward fails after Ask succeeded, or markSent fails after a dispatch, is the message re-sent on retry and then reported as dropped although the orch holds it?"
  - "internal/autonomyengine/mailbox.go drop hub event: for a post with an empty Run, is the event filed under agentname.TaskSlug(message.From) as forwardPost does, or under an empty slug?"
---

Every round-1 finding is open, so each entry restates its site and question for a fresh reviewer.
