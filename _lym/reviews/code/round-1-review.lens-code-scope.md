```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

## Goal points

The record has no Decisions section and no `Added after Discussion` entries, so the goal points come from `## Goal` alone:

- **G1:** A reply carries the strand the answered message was delivered to. This means a new `HubMail` field, set by `ReplyWith` and sent in the deliver request.
- **G2:** `Deliver` compares `sent.To` with that strand.
- **G3:** The replying hub vouches for the holder.
- **G4:** The goal says the machine path has the same limit. Read as part of the gap to close, it asks for the same fix on the machine path.
- **G5:** The F2 ruling's text and test are reversed: the doc text and the test row that pin the refusal of a forwardee's reply.

## Changes and where they trace

- **C1** adds `HubMail.DeliveredTo` (`receive.go:57-59`). Traces to G1.
- **C2** makes `ReplyWith` journal `DeliveredTo: original.DeliveredTo` and updates its doc comment (`verbs.go:332`, `verbs.go:372`). Traces to G1.
- **C3** adds `outboundEntry.DeliveredTo` and carries it through `applyOutbound`, `applyCarried` and `carryRecords`, plus the `record.DeliveredTo` comment (`fold.go:153-154,539,664,828`; `journal.go`). Forced by G1: without it the field would not survive a replay or a retention carry.
- **C4** makes `outboundWorker.attempt` send `DeliveredTo` (`outbound.go:357`). Traces to G1.
- **C5** adds the holder check in `Deliver`, `cmp.Or(mail.DeliveredTo, mail.Sender)`, and changes the refusal text (`receive.go:164-166`). Traces to G2.
- **C6** makes `Confirm` compare `sent.DeliveredTo == mail.DeliveredTo` (`receive.go:121`). Traces to G3.
- **C7** rewrites the cross-hub reply lines in `doc.go` and the `Deliver` doc comment (`doc.go:410-413`; `receive.go:129-132`). Traces to G5, and is also forced by C5.
- **C8** changes `crosshub_test.go`: the forwarded-reply row now expects acceptance, and the mutation table gains a `DeliveredTo` row (`crosshub_test.go:319,363-387`). Traces to G5, and is forced by C5 and C6.

## Goal points and the changes that build them

- **G1:** C1, C2, C4, with C3 forced.
- **G2:** C5.
- **G3:** C6.
- **G4:** none.
- **G5:** C7, C8.

No change goes beyond scope: every hunk traces to a goal point or is an edit one forces.

## Findings

**F1**
- severity: MEDIUM
- class: scope
- location: `internal/creelengine/machineinbound.go:94`
- summary: The goal says the machine path has the same limit. The diff leaves that path unchanged and the commit message does not mention it.
- evidence:
  - The machine-inbound reply check still compares `sent.To != mail.Sender` (`machineinbound.go:94`).
  - `replyAcrossMachinesLocked` journals no delivered-to strand (`crossmachine.go:186-189`).
  - The commit message (89a84b4a) speaks only of mail from another hub.
- why the change description's reason does not hold: it says a forwardee that is not an orch cannot reply across machines. That leaves out a forwardee that is an orch.
  - `forward.go:33-39` lets a machine-inbound message be forwarded to any strand of this hub.
  - `requireOrchSender` (`crossmachine.go:135-140`) admits any orch name.
  - So an orch the message was forwarded to can reply, and the asking machine refuses that reply.
- fix: Either carry the delivered-to strand on the machine reply path and check it in `machineinbound.go`, or get a parent ruling that keeps the machine path out of scope. If the parent rules it out, state the omission and its reason in the commit message.

Tool calls: none. The inherited context already held every file and line cited. No throwaway repository was created.
