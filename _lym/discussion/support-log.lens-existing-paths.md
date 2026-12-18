```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code that already runs and reads or writes the state D1–D5 touch.

**Findings**

1. **MEDIUM — D4 and D5 (wording of the notice when a message comes back at the hour).**
   - **Summary:** D4 says a message no carrier settles comes back "with the existing notice". That notice's way forward only names Slack steps, so it misleads for a message that passed on the link route.
   - **Evidence:** `machineHoldWayForward` in `internal/creelengine/machinemail.go` answers `MachineUnsettled` with "ask the operator to check that this hub's slack relay runs and that a slack button of this hub is on". It answers `holdButtonOff` with "ask the operator to turn your slack button on".
     - Case 1: a Slack-less machine. Its link closes after the post, or the meeting record was stale (the record's first open risk). The message returns `MachineUnsettled` and the orch is sent to set up Slack.
     - Case 2: a machine with Slack set up but the button off, and the link stalls past the two-minute handover. The relay reports `button-off`, and at the hour the orch is told to turn the button on, though the link is the route D1 opened.
     - D5's file list leaves out `internal/creelengine/machinemail.go`, and D2's both-routes wording covers only the send refusal.
   - **Fix:** add the returned-message way forward to D5 (or D2) for a machine without Slack readiness: name the peer link (`lym peer status` or `lym peer approve`) next to the Slack step. Add a `Review:` or bridge-table criterion for it.

2. **LOW — D4 (relay notice while the link carries the message).**
   - **Summary:** on a machine with Slack set up, button on and no `lym approve` for the peer, a link post the link has not settled within two minutes makes the relay post a `[slack relay]` notice. The notice tells the orch to type `lym approve`, though the link will carry the message.
   - **Evidence:** `sendOne` reaches the `peer-unapproved` `hold` once the handover passes. `hold` posts a notice in the orch's channel and mails it to the orch once per episode. The link resends a letter only after a minute, and its poll backs off to 30 s, so passing the two minutes is plausible.
   - **Status:** this behaviour predates the task. D1 makes it more common, because machines that rely only on the link and never `lym approve` now pass the gate. The record does not mention it.
   - **Fix:** either note it in Open risks, or have the relay not hold `peer-unapproved` with a notice for a machine the shared reader (D3) shows as link-carried.

**Paths traced**

- **D1, `hubgeom.SlackGeometry` read first in `SendReady`:** survives. It builds only paths, needs only the per-user directory and reads no tokens. A Slack-less machine reads it.
- **D1, `hasButton` and the beam list through the prime's dobby start:** survives. It needs no Slack.
- **D1, `postMachine` and `replyAcrossMachinesLocked`, then `TakeMachineOutbound` and `PeerMail.Outbound`:** survives. Both carriers are handed every pending message, and the peer service needs no Slack.
- **D1, `spendSlackBudget` and `refundSlackBudget`:** survives as D4 says.
- **D1 and D4, relay `sendOne` after the handover:** survives. The `button-off` report comes before the approval check, so the relay posts nothing the Slack route refuses. The side effects are findings 1 and 2.
- **D1, `returnDueMachine` at the outbound hour:** the return itself survives. Its wording breaks, finding 1.
- **D1, `SettleMachineDelivered` after a relay hold:** survives. A link settle clears a `button-off` hold.
- **D3, the relay's `linkCarriedMachines`, which posts everything when the record does not read, and the gate's new reader, which falls back to Slack readiness:** survives. D3 keeps each caller's own answer to an unreadable record.
- **D3, `netstate.PeerDirs` read from the creel daemon process:** survives. The daemon is untented and runs as the same user as the peer service, which keeps the meeting record in the per-user state.
- **D5, `errNoBridge` and the `postMachine` nil-bridge refusal:** wording only; survives.
- **D5, prose elsewhere:** the glossary's "slack button" lines and `docs/overview.md` speak only of Slack posts, not machine mail. Nothing misses D5 there.

**Tool calls**
- grep for "slack button" in the `internal` `.md` files and in `docs`: my context did not show whether the glossary or docs tie machine mail to the button.
- `hubgeom.SlackGeometry`: to check whether the first read in `SendReady` fails on a Slack-less machine. My context had not read it.
- The relay's `report` and `hold` and the creel Slack wording in `machinemail.go` and `outbound.go`: to see what a hold or a return tells the orch.
- `machineHoldWayForward` and `returnMachineLocked`: to confirm the returned-message way-forward text.
