```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the decision record.

**Decisions.** The record is the only answer key. Its `## Goal` holds the board entry, and it has no `Added after Discussion` entries.
- **G1:** carry the delivered-to strand on the machine-outbound reply record (`replyAcrossMachinesLocked`).
- **G2:** carry it through the Slack relay's envelope.
- **G3:** check it in the machine-inbound reply guard, like `HubMail.DeliveredTo` on the hub path.
- The Goal's second paragraph, the earlier arbiter's F4 ruling, is background that this goal reverses. It asks for no change of its own.

**Per change**
- **C1:** `crossmachine.go` `replyAcrossMachinesLocked` sets `deliveredTo` and writes it on the record. Traces to G1.
- **C2:** `fold.go` (`machineOutboundEntry.DeliveredTo`, `applyMachineOutbound`, `applyCarried`, `carryRecords`) and `machinemail.go` (`MachineOutbound.DeliveredTo`, `TakeMachineOutbound`). Forced by C1, so the field reaches the relay.
- **C3:** the envelope field. This covers `MachineEnvelopeDeliveredToKey`, `MachineEnvelopeWidth`, `widestMachineLine` and `validateMachineLine` taking `deliveredTo`, plus `BridgeEnvelope.DeliveredTo`, `FormatBridgeMessage`, `ParseBridgeMessage`, `bridgeout.go` `sendOne` and `bridgein.go` `deliver`. Traces to G2.
- **C4:** `machineinbound.go`: `MachineMail.DeliveredTo` and the `DeliverMachine` guard's holder. Traces to G3.
- **C5:** doc and comment updates in `creelengine/doc.go`, `slackengine/doc.go` and the `journal.go` `DeliveredTo` comment. Forced by C1, C3 and C4.
- **C6:** test changes in `machinemail_test.go`, `bridgemessage_test.go` and `verbs_test.go` (the `MachineEnvelopeWidth` signature). Forced by C1–C4.
- **C7:** `docs/research/run-time-savings-study.md` link fix, commit da4282452. Traces to no goal point.

**Per decision**
- G1: C1 and C2.
- G2: C3.
- G3: C4.
- No decision is left without a change.

**Findings**

1. **LOW, class `scope`.** Location: `docs/research/run-time-savings-study.md:291` (commit da4282452).
   - Summary: the link fix traces to no goal point. No traced change forces it, and no `Pattern-Departure:` trailer names it; the commit message is only "fix: point the parallel-batches study link at its real path". The change description (`_lym/landing/summary.md`) does not mention it either.
   - Why only LOW: `_lym/kept/gatefix/Darn-Write-5-0/verify/report-1.md:8` shows the verify gate failing on that broken link (`internal/lymcwd/docslink_test.go:429`). The base commit 764fd4141 brought the link in, so the fix unblocked the gate rather than adding behaviour.
   - Fix: keep the edit and record why it is in this run, as a line in the change description naming the gate failure it clears. Otherwise defer it to the parent as a correction to the record.

Tool calls: none. Throwaway repositories created: none.
