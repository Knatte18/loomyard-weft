---
round: 1
focus:
  - "machineinbound.go DeliverMachine reply guard: the holder now comes from mail.DeliveredTo, a field the remote relay's envelope supplies. Settle whether any orch on the other machine can now end a wait by naming the asked orch in delivered-to, and whether that trust matches the hub path's cmp.Or(mail.DeliveredTo, mail.Sender) in receive.go or widens it."
  - "machineinbound.go DeliverMachine: mail.DeliveredTo is fed into agentname.FormatMachineAddress and validateMachineLine without its own check there; only ParseBridgeMessage parses it. Settle whether DeliverMachine, as a store entry point, should refuse a malformed or non-orch delivered-to itself, and whether the id-clash check over held messages should compare DeliveredTo."
  - "Mixed-version machines: ParseBridgeMessage before this diff refused a seventh field and any unknown field after reply-to. Settle what an older receiving relay does with a forwardee's reply carrying delivered-to (dropped, held, cursor stuck), and whether the commit message's claim that an older relay still parses the delivered-to orch's own reply is all the compatibility the change needs or leaves the forwarded case unstated."
  - "crossmachine.go replyAcrossMachinesLocked sets deliveredTo only when original.DeliveredTo != sender.Name, mirroring crosshub.go. Settle that this holds after several forwards and when the message is forwarded back to the orch it was delivered to, and that MachineEnvelopeWidth/validateMachineLine use the same deliveredTo on the sending side (reply) and the receiving side (DeliverMachine), so a line accepted on one side is not refused on the other."
  - "fold.go, machinemail.go, journal.go: check DeliveredTo survives every path of a machine-outbound entry (applyMachineOutbound, applyCarried, carryRecords, TakeMachineOutbound, any hold/retry record), and whether the reworded journal.go DeliveredTo comment still describes both the hub-outbound and machine-outbound use, given the machine path leaves it empty for the delivered-to orch's own reply."
  - "Tests: machinemail_test.go's renamed reply-guard case and the take case, and bridgemessage_test.go's new format/refuse cases. Settle whether the relay in-path (bridgein.go deliver passing envelope.DeliveredTo) and out-path (bridgeout.go sendOne) are exercised anywhere, whether the width-bound test's change still checks the widest envelope, and whether the renamed test still says what it checks."
  - "Scope: commit da4282452 fixes a docs link in docs/research/run-time-savings-study.md, outside the decision record's goal. Settle whether this departure belongs in the run and is recorded."
  - "Doc comments in creelengine/doc.go, slackengine/doc.go, bridgemessage.go and crossmachine.go: check each new sentence against the code (field order, when the field is set, 'A reply naming no such orch counts its sender as that orch') and against the repository's comment and wording conventions."
---

The decision record's goal reverses the prior run's F4 ruling that kept the machine path's old reply guard;
this diff carries delivered-to through the machine-outbound record, the relay envelope and the machine-inbound guard.
Focus is on the trust the new field grants, compatibility of the envelope change across relay versions,
persistence of the new field through the journal fold, and whether tests reach the relay paths.
