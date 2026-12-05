---
round: 2
focus:
  - "internal/reportengine/orchsettles.go, settleTimeOf and computeOrchSettles: settle whether an orch settle time ends when the next history entry's producer call began (StartedAt, else At) rather than at that entry's verdict stamp, and whether two hand-back records naming one stop index count once."
  - "internal/hubevents/importance.go, importantKinds and Important: settle whether a KindSettle or KindTriage event by a mechanical actor such as go-rule or parent, or by the dobby, is left out of digest.md and --important, while a settle by the operator, orch, arbiter, tackler or piecer stays in; check that the doc comments, internal/hubevents/doc.go, internal/reportcli/digest.go help text and _lym/landing/summary.md describe the same rule."
  - "internal/hubevents/replayer.go, Apply: settle whether a digest.md write failure is logged and leaves the by-entry replay of the Bolt commit succeeding, as the append path in record.go does."
  - "contracts/orchrole/role-triage.md, contracts/orchrole/orch-role.md and README.md: settle whether the triage coverage at full (bug, enhancement and feature notes, a note with a triage_skip reason left out) and the orch's way to set triage_skip and read digest.md or lym report digest --important are worded consistently with internal/dobbyengine/triage.go."
  - "pattern/PATTERN-hub-events.md: settle whether the background states that an append commits the record file and digest.md, and that hubevents.Replayer claims and renders digest.md again."
---

Round 2 re-reviews the whole range; the entries name where round 1 found the range weakest.
