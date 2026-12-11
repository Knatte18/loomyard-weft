```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced every function and branch the diff adds or changes with concrete inputs.

**Cases run**

1. `replyAcrossMachinesLocked` (`crossmachine.go:204-217`):
   - The delivered-to orch `ly:orch` replies itself: `original.DeliveredTo == sender.Name`, so `deliveredTo` is "" and no field is written. Correct.
   - `orch` forwards to `orch2` and `orch2` replies: `deliveredTo = ly:orch`. Correct.
   - `orch` forwards to `orch2`, which forwards back to `orch`, and `orch` replies: `DeliveredTo` is fixed at delivery (`machineinbound.go:133`, `To: mail.Receiver`), so it equals the sender and no field is written. Correct.
   - Two forwards, `orch` to `orch2` to `orch3`, and `orch3` replies: the field names `orch`. Correct.
   - A forwardee that is no orch replies: `requireOrchSender` refuses it before anything is journaled. Correct.
   - Journal append fails: the Slack budget is refunded, as before. Correct.
2. `MachineEnvelopeWidth` and `widestMachineLine`, empty `deliveredTo` against "ly:payments:orch": the empty case gives the old length, and the set case adds the space, key and name before `tented=1`. That matches what `FormatBridgeMessage` writes when reply-to is set. Correct.
3. `validateMachineLine` on both sides:
   - The sending side passes `(sender.Name, address.Name.String(), deliveredTo, text)`.
   - The receiving side passes `(address.Name.String(), mail.Receiver, mail.DeliveredTo, mail.Body)`.
   - After a relay round trip, `from`, `deliveredTo` and `body` match. The `to` argument has no machine prefix on either side, which predates the diff and is the same on both sides.
   - So no line accepted on one side is refused on the other because of the new field. Correct.
4. `DeliverMachine` reply guard (`machineinbound.go:120-127`):
   - Empty `DeliveredTo`: the guard checks the sender, as before. Correct.
   - `DeliveredTo` `zz:orch` and sender `osl::zz:pay:orch`: holder is `osl::zz:orch`, which matches `sent.To`, and the wait ends. Correct.
   - `DeliveredTo` `zz:other:orch`: refused, and the refusal names the holder. Correct.
   - `DeliveredTo` set to a non-orch or malformed name: the holder can never equal a `sent.To`, which is always an orch address, so it is refused. Correct, and no extra check is needed at this entry point.
   - `DeliveredTo` set with `ReplyTo` 0: the field is ignored by the guard and only lengthens the width check. This is harmless, and the parser cannot produce that combination.
   - Trust: the holder machine is the parsed sender's machine. A peer machine able to forge `delivered-to` could already forge `from=`, so trust stays per approved machine, the same as `cmp.Or(mail.DeliveredTo, mail.Sender)` in `receive.go:174`. Not widened.
5. `DeliverMachine` id-clash loop (`machineinbound.go:94-110`): a replay that differs only in `DeliveredTo` returns the held id without journaling anything new. No state is corrupted, so leaving `DeliveredTo` out of the comparison is harmless.
6. Fold:
   - `applyMachineOutbound` (`fold.go:591`) carries the field.
   - `applyCarried` (`fold.go:685`) carries it.
   - `carryRecords` (`fold.go:848`) carries it.
   - `fold.go:588` and `fold.go:682` are the only places that build a `machineOutboundEntry`. Holds update the entry in place.
   - `TakeMachineOutbound` (`machinemail.go:135`) carries it.
   - Correct.
7. `FormatBridgeMessage` and `ParseBridgeMessage`:
   - Round trip with all seven fields: correct.
   - Field count above 7: refused.
   - `delivered-to` without reply-to, after `tented=1`, with an empty value, or followed by an extra field: each refused.
   - `DeliveredTo` set with `ReplyTo` 0 is dropped by the formatter, and no caller produces that.
   - Correct.
8. `bridgeout.go` `sendOne` and `bridgein.go` `deliver`: the field is passed through unchanged. Correct.

**Findings**

- **LOW, design**, `internal/creelengine/crossmachine.go:204-207` (the forwardee-reply envelope as a receiving relay older than this change reads it).
  - **Summary:** a forwardee's reply carrying `delivered-to` is now skipped silently by an older receiving relay. That relay's `ParseBridgeMessage` refuses more than 6 fields and any field after reply-to other than `tented=1`. `handle` then answers `(true,false,nil)` at `bridgein.go:276-279`: the cursor passes, no notice is posted, and the asker's wait never ends.
  - **Before this change:** the same reply reached creel and was refused with a channel notice quoting the reason (`bridgein.go` `deliver` doc: a refusal skips the message with one notice quoting creel's reason).
  - **Effect:** the mixed-version failure moves from a visible refusal to a silent drop. The sending side still spends the Slack budget and counts the post as sent.
  - **Evidence:**
    - `bridgemessage.go:84` on the base: `len(fields) &gt; 6`.
    - `bridgein.go:276-279`.
    - The summary's Design decisions bullet says an older relay skips a forwardee's reply as a malformed envelope, without saying the operator is never told.

No other defects found.

Tool calls:
1. Grep for every place that builds a `machineOutboundEntry` or `MachineOutbound`, plus the `deliver` and `passed` spans of `bridgein.go`. My context did not show whether another path builds a machine-outbound entry, or how a skipped message is handled.

I created no throwaway repositories.
