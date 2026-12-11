# Accept a cross-machine reply from the orch a message was forwarded to

Mail across machines accepted a reply only from the orch the asking machine had sent the message to.
When the receiving hub forwarded that mail to another orch, the forwardee's reply was refused by the asking machine's reply guard (`sent.To != mail.Sender` in `machineinbound.go`), so the asker's wait never ended with the answer.
The machine path now carries the delivered-to orch the way `HubMail.DeliveredTo` does on the hub path.

## What changes

- `replyAcrossMachinesLocked` sets `DeliveredTo` on the machine-outbound reply record when the replying orch is not the orch the answered message was delivered to.
  A reply from the delivered-to orch itself names none, so an asking machine that does not know the field still reads it.
- Machine-outbound replies now set the existing `delivered_to` field of `record`.
  `machineOutboundEntry` (and the carried-over record built from it) and `MachineOutbound` gain a field to hold it, and `MachineMail` gains one on the inbound side.
- The Slack relay's bridge envelope gains an optional ` delivered-to=<name>` field.
  `FormatBridgeMessage` writes it after `reply-to=` and before `tented=1`, and only on a reply.
  `ParseBridgeMessage` accepts it only directly after a `reply-to=` and requires the name to parse as an agent name.
- The reply guard in `DeliverMachine` checks the sent message's `To` against the holder:
  the delivered-to orch on the sender's machine when the mail names one, and the sender address otherwise.
  The refusal text names that holder.
- `MachineEnvelopeWidth`, `widestMachineLine` and `validateMachineLine` take the delivered-to name, so the line-cap check counts the wider envelope.
- The package docs of `creelengine` and `slackengine` describe the field.
- `docs/research/run-time-savings-study.md`: one link is repointed to `weaver-parallel-study.md`.

## Design decisions

- The delivered-to field is optional and absent on a reply from the orch the message was addressed to, so envelopes and records of that case are unchanged.
- The guard still requires `sent.From == mail.Receiver`, so a forwardee can answer only a message this hub sent from the receiving orch.

## Merge danger

**Door:** one-way
**Blast radius:** creel

The bridge envelope is read by the other machine's binary and is posted to Slack, and machine-outbound replies now set the existing `delivered_to` journal field.
An asking machine on an older binary refuses any field after `reply-to=` other than `tented=1`, so a forwardee's reply is dropped there until that machine upgrades.
A mistake in the guard would admit or refuse replies on the cross-machine path.

## To check by hand

- No cross-machine run was performed between two real hubs with a forwarded message and a reply from the forwardee.
