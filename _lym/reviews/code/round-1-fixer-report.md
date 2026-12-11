---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Round 1 fixer-report

F4 is `decision`-class and left to the parent; no ruling on it reached this round.

## Changes

- **F1** (commit `d87a2b481`): `ReplyWith` in `internal/creelengine/verbs.go` journals `DeliveredTo` on an outbound cross-hub reply only when the replier is not the strand the answered message was delivered to.
  The asked strand's own reply carries no field, so an asking hub on a binary that drops the field gets a matching confirm tuple.
  The field comments now say only a forwardee's reply sets it: `receive.go` (`HubMail.DeliveredTo`), `fold.go` (`outboundEntry.DeliveredTo`), `journal.go` (`record.DeliveredTo`), the `ReplyWith` doc and `doc.go`.
  Coverage gap closed: the row `TestStore_Mail/Reply_ToAMessageFromAnotherHubIsJournaledOutboundPostsNothingLocallyAndAlsoWorksForTheStrandItWasForwardedTo` in `verbs_test.go` now asserts that `Confirm` answers yes to the asked strand's reply without `DeliveredTo` and to the forwardee's reply with it.
  Red-checked: with the condition broken to `original.DeliveredTo != ""`, the row failed at `verbs_test.go:924` with `Confirm({SendingID:2 Sender:ly:alpha:driver ... DeliveredTo: ...}) = false; want true`. The restore left `git diff` empty.
- **F5** (commit `d87a2b481`): the `Deliver` doc in `receive.go` now says the sending hub's confirm checks the holder against its journal,
  and that on a sending hub that does not know the field only its rule that the replier holds the message bounds the holder.
- **F6** (commit `d87a2b481`): the reply guard's refusal in `receive.go` now names `mail.Receiver`, the asking strand, as the way forward.
  The stranger row at `crosshub_test.go:354` still holds.
- **F2** (`_lym/landing/summary.md`, uncommitted because `_lym` is owned by the loop): the Design decisions bullet now says only a forwardee's reply carries `delivered_to`,
  and that an older asking daemon refuses a forwardee's reply in its reply guard as before and gets the old tuple for every other reply.
  The What changes bullets and the Tests section name the narrowing and the new assertion.
- **F3** (`_lym/landing/summary.md`, uncommitted): `**Door:**` is now `one-way`, and `**Blast radius:**` stays `creel`.
  `lym loom validate-description` answered ok.

Gate: `lym gate test ./internal/creelengine` passed after each commit, with 537 passed, 0 failed and 1 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: the twin refusal in `machineinbound.go` still told the replier to post anew to itself. **Fixed** (commit `b13200453`): its way forward now names the asking orch by its machine address, `agentname.FormatMachineAddress(current, mail.Receiver)`.
  `machinemail_test.go`'s assertions on that refusal match only `"#999"`, `"lym creel post"` and `"never sent to …"`, so they still hold, and the package gate passed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
