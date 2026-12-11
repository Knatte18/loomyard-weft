---
round: 1
focus:
  - "Trust rule in receive.go Deliver and Confirm: the reply's DeliveredTo now picks which sent message the reply may answer. Does the sending hub's Confirm, now comparing sent.DeliveredTo, vouch for DeliveredTo in every case? Check a replying hub on older code: its Confirm ignores the unknown field, so a forged DeliveredTo would be confirmed. Settle whether the change needs a guard for that, or a recorded ruling that accepts it."
  - "Scope against the goal: the decision record says the machine path has the same limit. crossmachine.go's reply record, around line 188, carries no DeliveredTo, and the machine-inbound reply check is unchanged. Settle whether the machine path was meant to be covered, and if it was left out, whether the commit message or the docs say so."
  - "receive.go's duplicate-delivery lookup, around line 258, matches a re-sent message on From, DeliveredTo-as-Receiver, ReplyTo, ExpectReply, Posted and body hash, but not on the new HubMail.DeliveredTo. Settle whether a retried reply whose DeliveredTo differs should count as the same message, and whether this lookup must agree with Confirm's tuple."
  - "Reuse of the journal field: journal.go's record.DeliveredTo now carries a second meaning on outbound reply records. Look at the fold.go paths that read rec.DeliveredTo (applyOutbound, applyCarried, carryRecords, and the inbound folds that cmp.Or it with rec.To). Settle whether any path reads it for the wrong event, and whether an old journal or a carried record replays correctly."
  - "The refusal message in Deliver now says the message was never sent to the holder, but its way-forward line still tells the reader to post to mail.Sender. Settle whether the two halves agree, and whether the existing stranger test still pins the right wording."
  - "Earlier ruling reversed: the arbiter of creel-cross-hub-reply-sender (F2) ruled that a forwardee's reply is refused, and this diff rewrites that doc text and test. Check that doc.go, the Deliver doc comment, the verbs.go ReplyWith comment and the HubMail/outboundEntry field comments all state the new rule the same way. Check the wording too, e.g. doc.go's line that a reply naming no such strand counts its sender as that strand."
  - "Test coverage in crosshub_test.go: the forwarded-reply row now expects acceptance, and the Confirm tuple table gains a DeliveredTo row. Settle whether a reply whose DeliveredTo names a strand the asker never sent to is still refused, and whether the existing tests pin the fallback to the sender when DeliveredTo is empty. Weigh test economy before asking for new rows."
---

The decision record has only its Goal section filled in.
The diff is one commit across seven files in internal/creelengine.
It adds a DeliveredTo wire and journal field, so the reply check compares the asker's sent.To with the strand the message was delivered to.
These entries look at the new trust rule, the machine path the goal mentions, the field's second meaning in the journal, and the reversal of the earlier F2 ruling.
