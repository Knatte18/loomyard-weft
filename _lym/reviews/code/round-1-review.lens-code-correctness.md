```yaml
lens: code-correctness
outcome: reported
```

My task: run the code-correctness lens over each function and branch the diff adds or changes.

**Each function or branch, the case I ran, and the result**

- **`Store.ReplyWith`, cross-hub branch (verbs.go:370-373).**
  - Forwarded message: inbound #N has DeliveredTo=alpha and Holder=beta, and beta replies. The record carries DeliveredTo=alpha. Correct.
  - Message that was never forwarded: DeliveredTo equals the holder. Correct.
  - Inbound record from an old journal with no `delivered_to`: `applyInbound` falls back to `rec.To` (fold.go:564), so the field is never empty. Correct.
- **`applyOutbound` (fold.go:539).** A new reply record keeps DeliveredTo. An old outbound record keeps an empty DeliveredTo, so `Deliver` falls back to the sender. Correct.
- **`applyCarried` for outbound records (fold.go:664) and `carryRecords` (fold.go:828).** A pending reply survives the carry and keeps the same DeliveredTo, so a retry matches `Confirm`. Correct.
- **`outboundWorker.attempt` (outbound.go:357).** Plain mail has an empty DeliveredTo and the field is omitted on the wire. A reply carries it. Correct.
- **`Store.Confirm` (receive.go:121).**
  - New sender, new receiver: the tuple matches. Correct.
  - Forged DeliveredTo: refused. Correct.
  - Receiving hub on an older binary: it decodes HubMail without the unknown `delivered_to` key. It then asks the new sending hub to confirm with DeliveredTo="" while `sent.DeliveredTo`="alpha". `Confirm` answers no, so the receiving hub journals a drop and refuses. The worker gets `deliveryRefused` (outbound.go:386-387), which is an answer, so the reply returns and is never retried. **Wrong** (F1).
- **`Store.Deliver` reply guard (receive.go:164-166).**
  - DeliveredTo empty, sender alpha, `sent.To` alpha: accepted. Correct.
  - DeliveredTo=alpha, sender beta (forwardee), `sent.To` alpha: accepted, and the `Confirm` call then checks DeliveredTo. Correct.
  - DeliveredTo=gamma, `sent.To` alpha: refused, naming gamma. Correct.
  - Sending hub on an older binary: `Confirm` ignores DeliveredTo, but the old `ReplyWith` holder check means the sender really held #N. A forged DeliveredTo is accepted only when it equals `sent.To`, so a stranger gets nothing. Correct.
  - Refusal text: the way-forward still names `mail.Sender`, which is the replier, so it tells the replier to post to itself. That code predates this diff, but the diff edits this line. **Wrong** (F3).
- **`heldLocked` (receive.go:258).** Retry of the same outbound: DeliveredTo comes from the journal and never changes. Two delivers that differ only in DeliveredTo: the second matches the held message and answers accepted with the held id, storing nothing. Harmless. Correct.
- **Test row `DeliveredTo` mutation (crosshub_test.go:319).** `truth` is plain mail with an empty DeliveredTo. Setting it to beta makes `Confirm` answer no. Correct.

**Findings**

1. **F1. MEDIUM, design. `internal/creelengine/receive.go:121`.**
   - Summary: `Confirm` now requires DeliveredTo to match, and every cross-hub reply carries a non-empty DeliveredTo. A receiving daemon on an older binary decodes the deliver without the field and asks for a confirm without it. The new hub answers no, so every cross-hub reply to an old-binary hub is dropped and returned unretried, including the reply from the asked strand itself.
   - The summary's design decision says an old asking daemon "refuses a forwardee's reply as before". That is false: it refuses all replies.
   - The exposure lasts while daemons on old and new binaries coexist, for example until an old daemon's binary-replaced poll (server.go:25, one second) fires, or for good between hubs that run different lym binaries.
   - Evidence: receive.go:121, receive.go:273-275 (the confirm resends the decoded mail), verbs.go:372 (DeliveredTo is always set), fold.go:564 (the fallback means it is never empty), outbound.go:386-387 (a refusal is returned, not retried).
   - Possible fix: compare only when the sent entry's DeliveredTo is not the sender, or treat an empty DeliveredTo in the confirm as matching. Either keeps the downgrade path working; the trust trade-off of each needs to be stated.

2. **F2. LOW, design. `internal/creelengine/receive.go:166`.**
   - Summary: the refusal now names `holder` as the strand the message was never sent to. Its way-forward is still `lym creel post &lt;mail.Sender&gt;`.
   - This reason reaches the replying hub's sender, who is `mail.Sender`, so it tells the replier to post to itself. The asker, `mail.Receiver`, is the strand to post to.
   - The way-forward was wrong before this diff, but the diff edits this line and leaves the two halves disagreeing.
   - Evidence: receive.go:166, outbound.go:386-387.

No other function or branch in the diff gave a wrong result, misreported an error or left state inconsistent on a failure path.

The F2 discussion of the old-binary forge in `Deliver` checked an older sending hub. Its risk depends on the old `ReplyWith` holder check (verbs.go:350), so DeliveredTo can only name the strand #N was actually sent to, and only for a sender that held #N. No finding.

Tool calls:
- `sed -n 358,400p internal/creelengine/outbound.go`: how `attempt` treats a `deliveryRefused` answer, retry or return. My context held only lines up to 357.

No throwaway repositories created.
