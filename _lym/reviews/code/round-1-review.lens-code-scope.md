```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the board entry's goal points (D1–D5) and to any `Added after Discussion` entries. The record has no such entries.

**Per change**
- **C1. `SendReady(orch, machine)` signature and both callers.** Covers `crossmachine.go` `postMachine` passing `address.Machine` and `replyAcrossMachinesLocked` passing `original.SendingMachine`, the interface doc, and creelfake's `SendReady(orch, _ string)`. Traces to D1.
- **C2. The link route in `slackBridge`.** Covers `meetingOf`, the `peerDirs` seam filled by `netstate.PeerDirs` in `newSlackBridge`, the early `nil` on `CarriesMail`, the split-out `slackSendReady`, and the file header and type comments. Traces to D1; the comments are forced by it.
- **C3. Refusal wording.** Covers `peerLinkStep` and `tentedPeerVerbs`, the non-orch refusal with no slack button, and the `%w; or, to carry the mail without Slack:` wrap. Traces to D2. The button-off text changed to "so the Slack relay carries none of its mail across machines", which traces to D5.
- **C4. `peerservice.Meeting.CarriesMail`** and its use in `bridgeout.go` `linkCarriedMachines`. Traces to D3, with a different shape (see the finding below).
- **C5. `machineHoldWayForward` and `peerLinkWayForward`** for `bridge-unsettled` and `button-off`. Traces to D4.
- **C6. `lym peer list` output.** Covers the `linked` and `mail` fields, `meetings_error`, the `runList` doc, the `peercli/doc.go` line and the `peercli/cli_test.go` assertion. Traces to D4. `meetings_error` and the doc line are forced, since reading a record that can fail needs some answer and the verb's doc describes its output.
- **C7. "Slack bridge" → "machine bridge" wording.** Covers the `crossmachine.go` comments and refusals (`postMachine`, `errNoBridge`), `creelengine/doc.go`, `server.go` `Options.Bridge`, `pool.go` `bridge`, `slackengine/doc.go`, the machine sentence of the post help, and the Across machines rule in `PATTERN-agent-addressing.md`. Traces to D5. Two edits are forced by D5: `verbs_test.go` and the creelfake `bridge.go` header.
- **C8. Shortened post help** (commits `d059b74ec` and `62b5516da`). They rewrite the `--reply` paragraph and drop the `--expect-reply` line. These are forced by C7: the D5 sentence pushed `Long` over `maxLongBytes` (`cmd/lym/clitree_test.go:167,280`), and the commit message says so. Not unrequested scope. Whether behaviour statements were lost belongs to the other lenses.
- **C9. Tests.**
  - New `TestSlackBridge` rows and the `slackSetup` type trace to the D1 and D2 acceptance criteria.
  - The `TestCreelCLI` link row traces to D1.
  - `readySlackBridge`'s `peerDirs` stub is forced by C2.

**Per decision**
- D1: C1, C2, C9.
- D2: C3, C9.
- D3: C4, partly; see the finding.
- D4: C5, C6.
- D5: C7, with C3's button-off text and C8 forced.

No decision goes unbuilt, and no change traces to nothing.

**Findings**
1. LOW · scope · `lymnet/peerservice/meeting.go:32`
   - **Summary:** the board entry's D3 asks for "one function in lymnet/peerservice beside `ReadMeetings` [that] answers the machines a linked, mail-taking meeting reaches". The diff adds a per-meeting predicate, `Meeting.CarriesMail`, instead. Each caller still reads the record and filters on its own: `slackbridge.go` `meetingOf` plus `CarriesMail`, and `bridgeout.go:71-86` `linkCarriedMachines`.
   - **Effect:** the linked-and-mail rule now lives in one place, so D3's rationale holds. The reader the entry names does not exist, and read-and-match is still written twice.
   - **Evidence:** board entry body ("D3 whole: …"); diff 006 lines 9-13; diff 004 lines 8-11; diff 001 lines 227-241.

Outside this lens: `contracts/orchrole/role-slack.md:24` still says to post across machines "while your slack button is on". It is not in the record's D5 list, so it is no scope gap here; it belongs to the code-affected-set lens.

Tool calls: none.
