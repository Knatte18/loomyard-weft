---
round: 2
focus:
  - "In internal/creelengine, list every path by which a sender's text reaches a strand (post, reply, inject in verbs.go, Forward in forward.go, hub delivery in receive.go, machine delivery in crossmachine.go) and settle for each whether mail from a tented sender can reach an untented strand, and whether a strand's inject into its own session still works."
  - "For the daily Slack byte budget of tented senders (spendSlackBudget and checkLocalSend in internal/creelengine/tenting.go, post, relayReplyCheck and ReplyWith in verbs.go, postMachine and replyAcrossMachinesLocked in crossmachine.go), settle whether the bytes counted match what was actually posted on every refusal and failure path, across a day change and with concurrent senders."
  - "In internal/shuttleengine/tenter.go (recordRevivalTented, reviveRecordingTented), settle which errors abort a revival, with shuttle.tenting off and on, what creel then judges the revived receiver to be, and whether the doc comments and the shuttleengine doc.go say the same."
---

The entries cover the three areas where the next round's changes bear on how mail is confined, counted and revived.
They do not limit the review to these areas.
