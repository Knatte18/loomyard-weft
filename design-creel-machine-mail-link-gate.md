# Creel machine mail passes the send gate over a mail-carrying peer link without Slack

`creel-machine-mail-link-gate` · Task · enhancement, creel, slack, farm, testkit, pattern · running · Code-Burler-Review

Decision record: [Sketch](decision-creel-machine-mail-link-gate.md)

Filed from the Sketch `creel-machine-ma-followup-2b2ddd`.

Takes: The decision record whole. The send check `MachineBridge.SendReady` in internal/creelengine/crossmachine.go takes the sender's name only; `postMachine` and `replyAcrossMachinesLocked` call it, and a reply has `original.SendingMachine` at hand. The relay's handover `(*bridgeSender).linkCarriedMachines` in internal/slackengine/bridgeout.go holds the one copy of the linked-and-mail rule today, over `peerservice.ReadMeetings`. `runList` in internal/peercli/list.go prints `link: "approved here"` and reads no meeting; `join.go` in the same package already imports peerservice. The way forward of a held or returned machine message is `machineHoldWayForward` in internal/creelengine/machinemail.go.
Delivers: D1 whole: `SendReady` takes the receiving machine, both callers in crossmachine.go hand it (the address's machine for a post, the original's sending machine for a reply), and creelcli's `slackBridge` passes the hub's or a beam's orch to an orch on a linked, mail-taking meeting with only the shortname from `hubgeom.SlackGeometry`, falling back to the Slack readiness check otherwise and on a record that does not read; creelfake's `Bridge` follows the new signature. D2 whole: every Slack-route refusal with no link names the link step of its meeting state, and the refusal of a sender that is no hub or beam orch names no slack button. D3 whole: one function in lymnet/peerservice beside `ReadMeetings` answers the machines a linked, mail-taking meeting reaches, and both the gate and `linkCarriedMachines` call it, each keeping its own answer to a record that does not read. D4 whole: `machineHoldWayForward` names the peer link steps for `bridge-unsettled` and `button-off`, and `lym peer list` prints each approved peer's `linked` and `mail` from `peerservice.ReadMeetings`. D5 whole: the wording in crossmachine.go, creelengine doc.go, `Options.Bridge` in server.go, `bridge` in pool.go, slackengine doc.go, the post verb's help in creelcli cli.go and the Across machines rule of pattern/PATTERN-agent-addressing.md; the PATTERN.md overview line keeps its text.
Exports: The shared reader of mail-carrying linked machines in lymnet/peerservice, called in production by creelcli's `slackBridge.SendReady` and slackengine's `linkCarriedMachines`, both in this part; the receiving-machine parameter of `MachineBridge.SendReady`, called by `postMachine` and `replyAcrossMachinesLocked` in this part; the meeting-record seam on creelcli's `slackBridge`, filled by `newSlackBridge` in this part; the `linked` and `mail` fields of `lym peer list`, read by the operator and named by D4's way forward in this part.

The part changes these packages:

- internal/creelcli (about 510 changed lines)
- internal/creelengine (about 120 changed lines)
- internal/testkit/creelfake (about 10 changed lines)
- internal/slackengine (about 30 changed lines)
- lymnet/peerservice (about 30 changed lines)
- internal/peercli (about 75 changed lines)
- pattern (about 5 changed lines)
