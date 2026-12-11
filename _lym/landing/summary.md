# Accept a cross-hub reply from the strand a message was forwarded to

A reply to mail from another hub was accepted only from the strand the asking hub sent the message to.
When the receiving hub forwarded that message to another of its strands, only the forwardee held it and could reply,
and the asking hub refused that reply, so the asker's `post --wait-reply` never ended with the answer.

## What changes

- `HubMail` carries a new `delivered_to` field: on a forwardee's reply, the strand the answered message was delivered to on the replying hub.
- `ReplyWith` journals an outbound reply with the answered inbound message's `DeliveredTo` when the replier is not that strand.
  The outbound fold, the carry snapshot and the outbound worker's deliver carry it through.
- `Deliver` on the asking hub checks its sent message's receiver against `DeliveredTo`, or against the reply's sender when the field is empty.
  The refusal names that holder, and its way forward names the asking strand.
- `Confirm` on the replying hub compares `DeliveredTo` with its journal too.
  So the replying hub vouches that the message was delivered to the strand the reply names,
  and a process cannot claim a holder the replying hub's journal does not hold.
- The machine reply guard's refusal now names the asking orch by its machine address in its way forward,
  instead of telling the replier to post anew to itself.

## Design decisions

- An empty `delivered_to` falls back to the sender, and only a forwardee's reply carries the field.
  A replying daemon built before this change sends no field and gets the old check;
  an asking daemon built before it refuses a forwardee's reply in its reply guard as before,
  and gets the old tuple for every other reply, so its confirm still matches.
- Mail across machines keeps the old check.
  Mail from another machine may be forwarded to any strand of this hub (`forward.go`), and `requireOrchSender` admits any orch,
  so a reply from an orch the message was forwarded to is still refused by the asking machine:
  the Slack relay's envelope carries no holder field.

## Tests

`TestDaemon_CrossHubDeliver` in `internal/creelengine/crosshub_test.go`:

- the row that pinned the refusal of a forwardee's reply now pins its acceptance:
  the asker's wait ends with the forwardee's reply and the receiving hub stores it;
- the field-mutation row gains a `DeliveredTo` mutation, which the sending hub's confirm refuses, so the mail is dropped.

`TestStore_Mail` in `internal/creelengine/verbs_test.go`:

- the cross-hub reply row confirms the asked strand's reply without `delivered_to` and the forwardee's reply with it.

## To check by hand

- The machine path's reply guard in `internal/creelengine/machineinbound.go` (`DeliverMachine`) still compares `sent.To` with the reply's sender,
  so a cross-machine reply from an orch the message was forwarded to is refused, unlike the cross-hub path.
  Confirm that this gap is acceptable to land; closing it needs a holder field on the Slack relay's envelope.

## Merge danger

**Door:** one-way
**Blast radius:** creel
