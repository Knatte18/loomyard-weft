```yaml
lens: code-correctness
outcome: reported
```

Correctness lens: I walked each function and branch the diff adds or changes with concrete inputs, including empty values and the failure of each call. Nothing came out wrong.

Per function or branch, the case I ran and the result:

- **`slackBridge.SendReady`, a geometry read that fails** (`internal/creelcli/slackbridge.go:81-84`): it returns the geometry's own error, as the existing `GeometryErrorIsReturned` subtest pins. Correct; D1 reads the shortname from that geometry on both routes.
- **`SendReady`, `hasButton` failing** (a beams read error, or `agentname.Format` failing on an empty shortname): the error is returned and no meeting is read. Correct.
- **`SendReady`, a pair's orch `ly:zz:orch` with a mail-carrying meeting**: refused before the meeting is read. The text names no slack button. Correct on both routes, as D2 asks.
- **`SendReady`, hub orch, meeting `osl` linked and taking mail, no token, no setup, button off**: returns nil, and neither `ForwardingOn` nor `RequireConfigured` is called. Correct.
- **`SendReady`, the same meeting with the Slack route also ready**: returns nil on the link check. Correct.
- **`SendReady`, meeting linked without mail, Slack ready**: falls to `slackSendReady`, which answers nil, so the post passes on the Slack route. Correct.
- **`SendReady`, `peerDirs` erroring, Slack ready**: passes on Slack. With the button off it refuses with the button step plus the read-error branch of `peerLinkStep`. Correct: an unreadable record counts as no link.
- **`SendReady`, `ForwardingOn` failing on a corrupt forwarding file**: the error is wrapped with `%w`, so the chain survives, and the link step is added. Correct; nothing is swallowed.
- **`meetingOf`, no record file**: `records.ReadJSON` gives the zero state, so it returns found false with a nil error. That lands in the "no meeting" branch. Correct.
- **`meetingOf`, machine `""`**: no match, so found false. A reply reaches the gate only for a machine-inbound original, whose `SendingMachine` is always set (`machineinbound.go:142`). Correct.
- **`peerLinkStep`, found with `Approves` false**: the approve or join step. A meeting can be linked only when both sides approve, so linked without `Approves` cannot occur. Correct.
- **`peerLinkStep`, found, `Approves` true, `Linked` false**: the approve-here, start-there, join-then-start step. Correct.
- **`peerLinkStep`, linked without mail**: the lym update and restart step. Correct.
- **`peerLinkStep`, `readErr` set from a `netstate.PeerDirs` failure**: the message reads "meeting record does not read: resolve peer directories: …". The wording is slightly loose but not wrong; no finding.
- **Name namespace, post**: the gate gets `address.Machine` (`crossmachine.go:125`), and the journal writes `ReceivingMachine: address.Machine` (`crossmachine.go:141`). The relay hands over by `carried[message.ReceivingMachine]` (`bridgeout.go:158`). Gate and handover use the same key. Correct.
- **Name namespace, reply**: the gate gets `original.SendingMachine`, and the journal writes `ReceivingMachine: original.SendingMachine` (`crossmachine.go:224`). A link letter's sender is `FormatMachineAddress(peer, …)` (`peermail.go:156`), with `peer = open.peer` (`mail.go:189`). That is the same name the meeting record keys on (`link.go:156,229`). Gate, handover and record agree. Correct.
- **Renamed machine**: a former name in an address is this machine's own and is refused by the parse. A peer that was renamed is keyed by the same string in gate and relay alike. No divergence between them.
- **`slackSendReady`, button off**: refuses with the status-bar way forward. With the button on and no token, `RequireConfigured`'s login refusal comes back. Correct.
- **`Meeting.CarriesMail`, zero value**: false. Linked and Mail both true: true. The relay's `linkCarriedMachines` behaves as it did before the diff. Correct.
- **`machineHoldWayForward`, `bridge-unsettled` and `button-off`**: the peer-link text is appended after `holdsAgain`. `noticeReturnedLocked` then appends ", then post it again …". The sentence reads through, and notices have no length cap (`outbound.go:176-191`). The other reasons are unchanged. Correct.
- **`runList`, `ReadMeetings` erroring**: `meetings` is nil, every approved peer gets `linked:false, mail:false`, `meetings_error` carries the way forward, and the exit is still Ok. No meeting gives false/false. A matching meeting copies its flags. Correct.
- **`creelfake.Bridge.SendReady(orch, _)`**: it ignores the machine and answers the refusal set for `orch`, or nil. Correct.
- **`TestCreelCLI` link row**: the real `newSlackBridge` geometry uses `machinename.Name` with a hostname fallback (`machinename.go:115-118`) under the hermetic XDG dirs `testmain` sets. A post to `ber` with no forwarding file hits the button-off refusal. The reply to `sto` (approving, not linked) also hits the button-off refusal. The test's flow matches the code.

No findings.

Tool calls:
1. `machinename.Name`, `peermail.go` Deliver sender, `list.go` `slices` import and `postMachine`'s journal record: I needed the name namespace and `ReceivingMachine` at journaling, which my context lacked.
2. The `lymnet/peerservice` meeting writes and the `Deliver` call site: I needed to confirm the peer name the link stamps on a letter matches `Meeting.Machine`.
3. `postNoticeLocked` and the body caps: I needed to check whether the longer way-forward notice could hit a length cap.

I created no throwaway repository.
