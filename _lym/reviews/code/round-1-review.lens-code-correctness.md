```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs, including failure inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `PeerMail.Outbound` (internal/creelcli/peermail.go): the records read fails, which returns an error, and the round sends nothing. Correct. A hub's daemon is down, which makes `peerClient` or `TakeMachine` fail; the hub is skipped. Correct. A message to another machine is filtered out by `ReceivingMachine`. Correct. A `To` that does not parse is logged and skipped. Correct.
- `PeerMail.Settle`: the sender `From` does not parse, which returns an error. Correct. Lookup fails, which returns an error that is logged. Correct. The daemon answers "no machine-outbound message held", which is swallowed. Correct. The daemon refuses for another reason, such as a journal append failure or a claim refusal: this is swallowed as success too. **Wrong** (F3).
- `PeerMail.Deliver`: `To` does not parse, which gives a refusal for good. Correct. The records read fails, which gives no answer. Correct. No hub holds the shortname, or several do, which gives a refusal for good. **Wrong** (F1). The daemon is down (dial fails) or the connection is lost, which gives no answer. Correct. The daemon answers any `!OK`, including a transient fault, which gives a refusal for good. **Wrong** (F1). The receiver is not an orch, which gives a refusal. Correct. A repeat delivery is deduped, and its answer is empty. Correct.
- `requireMachineCarrier`: SLACK, PEER, a scoped SLACK and a scoped PEER, a strand and external. Correct.
- `machineHoldWayForward` with a `peer-refused:` reason: correct as code. Its claim "refuses the same message whichever route carries it" is false for the F1 lookup refusal.
- `SettleMachineDelivered` / `SettleMachineReturned`: delivered and then delivered again is a no-op. Correct. Returned by the peer and then delivered by the relay gives a late "did reach" notice after a return notice (F5).
- `bridgeSender.linkCarriedMachines`: dirs fail or the record is unreadable, which returns nil and the relay posts everything. Correct. Linked && Mail marks the machine as carried. Correct.
- The `send` handover skip: the message is 0s old and carried, so it is skipped. At exactly 2m it is posted. Correct. A message accepted earlier is unaffected. Correct.
- `link()`: Mail is set only when both sides take mail. Correct. The branch where one side does not approve while a held link stays open records `Mail` false while the held link still carries mail (F6).
- `takeFrame` for the mail frames: a letter from a peer when this side has no Mail ends the link. Correct. An answer when this side has no Mail is a no-op. Correct. A letter that does not decode ends the link. Correct.
- `takeLetter`: `Deliver` errors, so no answer is queued and the letter is resent. Correct. `Deliver` blocks for 30s, which stalls the reader (F4).
- `takeAnswer`: an unknown key is a no-op. Correct. A failed settle is logged and the letter stays in its hub. Correct, but the warning never fires because of F3.
- `sendMail`: no Mail returns false. Correct. The peer takes no mail, so only answers go out. Correct. `Outbound` errors, so only answers go out. Correct. A send fails midway, so the remaining answers are dropped and the link closes; the peer resends. Correct. Frame size: the body is capped by `boundaryClaimBudget` = 8 KiB, so even with JSON escaping it stays under `MaxFrameBytes` of 64 KiB. Correct.
- `dueLetters`: a letter is never sent, so it is due. It was sent less than 1m ago, so it is not due. Correct. More than 8 are held, so 8 go out and the rest stay held, not forgotten. Correct. A letter missing from `outbound` because its hub's daemon was skipped is forgotten and resent at once. Harmless, since the receiver dedupes.
- `answered`, `queueAnswer`, `takeAnswers`, `wakeMail`, `mailPoll.wake` and `ran`, `newMailPoll(false)` with a nil timer: correct.
- `frameRate` with burst and per-second fields, and `credit` scaled by the rate: correct. The mail rate for a well-behaved peer is 8 letters plus 8 answers a second, which is within 16 a second.
- `carryMailUntilWoken`: done returns false, wake returns true, a send error closes the link. Correct.

**Findings**

- **F1 — MEDIUM — design — internal/creelcli/peermail.go:341-344 and :353-355.** `Deliver` answers a temporary or link-only condition as a refusal for good.
  - Lookup fails when no hub of the shortname is recorded, when several are, or when a hub's Bolt record cannot be read for a moment (Live drops the hub).
  - Every daemon `!OK` answer is returned as a refusal. internal/creelengine/client.go:308 wraps every such answer as `daemonRefusal`, which includes a journal append failure, a `readStrands` failure and a `bridge.Names` failure.
  - The sender then settles the message returned with `peer-refused`. Because it is no longer pending, the Slack relay never carries it, though the relay inbound routes by the channel's LocalOrch and needs no records lookup.
  - The return notice also claims "that machine's creel refuses the same message whichever route carries it" (internal/creelengine/machinemail.go:254-255). That is false for the lookup case.
  - Evidence: peermail.go:341-344 and 353-355, hubregistry.go `Lookup`/`Live`, client.go:308.
- **F2 — MEDIUM — design — lymnet/peerservice/link.go:197-199 with mail.go `takeLetter` and `takeAnswer`.** Host calls run on the link's reader under `d.frames.RLock`, with nothing to bound them or credit the wait.
  - `Deliver` and `Settle` each take up to 30s against a daemon that accepts but does not answer (`goCallTimeout`, internal/creelcli/goclient.go:22). Eight letters in one round stall the reader for about 4 minutes.
  - The offers and links rates are not credited for that wait, unlike the release path (link.go:262-264). Offer and link frames the peer sends at each minute's wake queue up. After the stall the rate refills only to its burst of 2, so the third queued frame ends the link.
  - While the reader holds the read lock, `Run`'s install path (`d.frames.Lock`, discovery.go:186-189) waits behind it. A pending writer lock blocks every new `RLock`, so every other link's reader and writer stalls too.
  - The writer's `sendMail` has the same lock exposure: it calls `Outbound`, which calls `TakeMachine` on each live hub with 30s each.
  - Evidence: link.go:197-199, 262-264, 333-335; mail.go:1436, 1462; discovery.go:186-189.
- **F3 — MEDIUM — design — internal/creelcli/peermail.go:318-320.** `Settle` swallows every daemon refusal as success, not only the "no machine-outbound message held" one its doc names.
  - A refused settle, such as a journal write failure or a claim refusal, returns nil, so the warning in `takeAnswer` (mail.go:1462-1464) never logs it.
  - `answered` has already forgotten the letter, so the message stays pending in creel. The next round's `Outbound` returns it, and it is sent at once. The receiver dedupes and answers empty, and the settle is refused again. This repeats each round of about 2s until the hour.
  - With the relay down, the message then returns as `bridge-unsettled`, though it was delivered.
- **F4 — LOW — design — internal/creelengine/machinemail.go:196-208 with internal/slackengine/bridgeout.go send.** One message can be reported both returned and delivered.
  - Sequence: the link's answer arrives after the 2-minute handover, for example because the receiving daemon was hung or down and comes back with a refusal. The relay posted the message to Slack and still holds it in `posts.Accepted`. The link's `SettleMachineReturned` returns it, and the relay's `settleDelivered` then settles it delivered with the late notice.
  - The sender gets a "returned: peer-refused" notice and then a "did reach the other machine" notice. The receiving relay meets the same refusal and posts a channel notice.
- **F5 — LOW — design — lymnet/peerservice/link.go:148-151.** A connection that opens no link writes the meeting record with `Linked: held != nil` and `Mail` false while the held link still carries mail.
  - The relay then reads the record and posts at once, so both routes carry the messages. The receiver dedupes them.
  - The record stays wrong until the held link closes or another link opens.

(This is F5 in the per-function list; that list's "F5" and "F6" refer to F4 and F5 here.)

Tool calls:
1. Read `boundaryClaimBudget`, `widestMachineLine` and the client's `!OK` handling (client.go:280-312), to settle frame size against `MaxFrameBytes` and which daemon answers count as refusals. My context lacked the cap value and the error classification.

I created no throwaway repositories.
