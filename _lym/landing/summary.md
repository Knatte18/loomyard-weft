# Accept a cross-machine reply from the orch a message was forwarded to

Mail across machines accepted a reply only from the orch the asking machine sent the message to:
`DeliverMachine`'s reply guard compared the sent message's receiver with the reply's sender.
When the receiving hub forwarded the message to another orch (forwarding admits any strand, and any orch may reply across machines),
that orch's reply was refused, so the asker's wait never ended with the answer.
Mail across hubs already handles this through the delivered-to strand a forwardee's reply carries; this change does the same across machines.

## What changes

- **Replying machine.** `replyAcrossMachinesLocked` journals the orch the answered message was delivered to as `DeliveredTo` on the machine-outbound reply,
  only when the replier is not that orch.
  The fold keeps it on the machine-outbound entry, carried records keep it across a day roll, and `TakeMachineOutbound` hands it to the relay.
- **Bridge envelope.** The relay writes it as a `delivered-to=<name>` field after `reply-to=` and before `tented=1`.
  `ParseBridgeMessage` accepts the field only after a reply-to and only when the value parses as an agent name.
  `MachineEnvelopeWidth` takes the delivered-to name, so the line-length check counts the longer envelope.
- **Asking machine.** The relay passes the field on as `MachineMail.DeliveredTo`.
  `DeliverMachine` checks the sent message against `<sender's machine>::<delivered-to>` when the field is set, and against the sender as before when it is not.
  A reply naming an orch the message was never sent to is still refused, and the refusal names that orch.

## Design decisions

- The field holds a bare agent name, not a `<machine>::<name>` address.
  The delivered-to orch always lives on the replying machine, so the asking machine takes the machine from the envelope's `from=`.
  An address would let the two machine names disagree.
- The delivered-to orch's own reply carries no field, so a relay that predates the field still parses every reply it accepted before.
  A relay that predates the field skips a forwardee's reply as a malformed envelope.
  That reply was refused before this change in any case.
- A forwardee's reply travels in the bridge channel of the forwardee and the asking orch, the same pair channel any new pair of orchs uses.

## Tests

- `TestStore_MachineInbound` gains rows for both sides:
  a reply from an orch the message was forwarded to is journaled with the delivered-to orch, and the delivered-to orch's own reply is journaled without one.
  On the asking side, a forwardee's reply naming the asked orch ends the wait and arrives as mail.
  One naming another orch is refused.
- `TestBridgeMessage` gains a round trip with the field and refusals for a field without reply-to, after `tented=1`, naming no agent, or followed by an unknown field.
  Its widest-envelope check now includes a delivered-to name.

## Merge danger

**Door:** one-way
**Blast radius:** creel
