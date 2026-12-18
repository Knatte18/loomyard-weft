# Relevant files

- `internal/creelcli/slackbridge.go` `slackBridge.SendReady`, `slackBridge.RelayPostReady`, `slackBridge.hasButton` — the send gate this task splits by route
- `internal/creelengine/crossmachine.go` `MachineBridge`, `postMachine`, `replyAcrossMachinesLocked`, `errNoBridge` — the two send paths that call the gate and the Slack-bridge wording
- `internal/creelengine/machineinbound.go` `Store.DeliverMachine` — delivery reads only names from the bridge, so it needs no Slack
- `internal/creelcli/peermail.go` `PeerMail.Outbound`, `PeerMail.Deliver` — the link carrier's host side over the creel daemons
- `internal/slackengine/bridgeout.go` `linkCarriedMachines`, `sendOne` — the relay's handover reader and its per-message button and approval checks
- `internal/creelengine/machinemail.go` `ReportMachineHold`, `SettleMachineDelivered`, `SettleMachineReturned`, `machineHoldWayForward` — pending, held and returned machine mail and the way forward D4 rewords
- `lymnet/peerservice/meeting.go` `ReadMeetings`, `RecordMeeting` — the meeting record that says a link carries mail
- `lymnet/peerservice/link.go` `approvesPeer`, `ownLinkFrame` — a link opens on approval on both sides and sets `Mail`
- `pattern/PATTERN-agent-addressing.md` — the Across machines rule D5 rewords
- `pattern/PATTERN-tent-exits.md` — the tented budget on posts to another machine
- `cmd/lym/machinemail_integration_test.go` `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` — delivers a link letter into a hub without Slack
