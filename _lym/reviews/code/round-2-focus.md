---
round: 2
focus:
  - "Mixed-binary compatibility of the cross-hub reply: in internal/creelengine/verbs.go ReplyWith's cross-hub branch, fold.go applyInbound's DeliveredTo fold, and receive.go Deliver/Confirm, settle whether a reply from an upgraded hub is still confirmed by an asking daemon on an older binary that decodes HubMail without delivered_to, and whether the comments describing DeliveredTo (receive.go HubMail field, fold.go outboundEntry, journal.go record, verbs.go ReplyWith doc, doc.go) match when the field is set."
  - "Change description (_lym/landing/summary.md): settle whether the Design decisions claim about an asking daemon built before the change matches the code's actual behaviour, and whether the Merge danger door is right given that the HubMail wire format and the journal's outbound records gain a delivered_to field."
  - "Machine path: internal/creelengine/machineinbound.go's reply guard (sent.To != mail.Sender) and replyAcrossMachinesLocked; settle whether the diff, commit message and change description handle or explicitly record the case of a forwarded-to strand, including an orch forwardee admitted by requireOrchSender, replying across machines."
  - "Wording in internal/creelengine/receive.go: settle whether the Deliver doc's claim about what the sending hub's confirm vouches for holds for both binaries, and whether the refusal message's way forward names the asking strand rather than the replier."
---

Every round-1 finding is still open, so each focus entry restates its site and asks the question again. None of them presumes an answer.
