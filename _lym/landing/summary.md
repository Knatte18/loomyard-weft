# Accept a cross-hub reply from the strand a message was forwarded to

A reply to mail from another hub was accepted only from the strand the asking hub sent the message to.
When the receiving hub forwarded that message to another of its strands, only the forwardee held it and could reply,
and the asking hub refused that reply, so the asker's `post --wait-reply` never ended with the answer.

## What changes

- `HubMail` carries a new `delivered_to` field: on a reply, the strand the answered message was delivered to on the replying hub.
- `ReplyWith` journals an outbound reply with the answered inbound message's `DeliveredTo`.
  The outbound fold, the carry snapshot and the outbound worker's deliver carry it through.
- `Deliver` on the asking hub checks its sent message's receiver against `DeliveredTo`, or against the reply's sender when the field is empty.
  The refusal names that holder.
- `Confirm` on the replying hub compares `DeliveredTo` with its journal too.
  So the replying hub vouches that the message was delivered to the strand the reply names, and a process cannot claim a holder the replying hub's journal does not hold.

## Design decisions

- An empty `delivered_to` falls back to the sender.
  A replying daemon built before this change sends no field and gets the old check;
  an asking daemon built before it ignores the field and refuses a forwardee's reply as before.
- Mail across machines keeps the old check.
  Only an orch posts to another machine, the Slack relay carries no holder field, and a forwardee that is no orch cannot reply across machines in any case.

## Tests

`TestDaemon_CrossHubDeliver` in `internal/creelengine/crosshub_test.go`:

- the row that pinned the refusal of a forwardee's reply now pins its acceptance:
  the asker's wait ends with the forwardee's reply and the receiving hub stores it;
- the field-mutation row gains a `DeliveredTo` mutation, which the sending hub's confirm refuses, so the mail is dropped.

## Merge danger

**Door:** two-way
**Blast radius:** creel
