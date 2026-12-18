```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision on one concrete case, end to end, using the data each step actually gets from the step before. D1 and D3 meet their purpose; D2, D4 and D5 each leave one case short.

**Each decision, the case used, purpose met or not**

- **D1 — met.**
  - Case: machine A has no Slack and an open link to B that carries mail. `ly:orch` on A posts to `B::ly:orch`, and B's `ly:orch` replies.
  - Post: `postMachine` gets the machine from `address.Machine`. The gate reads the record that `link.go:172-173` wrote (`Linked: true` and `Mail: true`), checks `hasButton`, and the message is journaled.
  - Carry: the peer service's `writeLink` and `sendMail` call `PeerMail.Outbound(peer)`. That calls `TakeMachine` as `&lt;shortname&gt;:PEER` and keeps the letters whose `ReceivingMachine == peer`.
  - Deliver on B: `PeerMail.Deliver` runs `DeliverMachine` with `Sender = FormatMachineAddress(peer, From)`, so the inbound message has `SendingMachine` set to the peer's machine name (`machineinbound.go:142`).
  - Reply on B: `replyAcrossMachinesLocked` can pass `original.SendingMachine` to the gate before it parses the address. That name is the one B's meeting record holds, so the reply passes the same way.
  - Settle: `PeerMail.Settle` runs `SettleMachineDelivered`. No step on this path needs Slack apart from `SendReady`.
- **D2 — partly met.**
  - Case: A has no Slack, and B is approved with `lym peer approve`, but B is offline, so the meeting is approved but not linked.
  - The refusal names `lym peer approve`, a step the operator has already taken. See F2.
- **D3 — met.**
  - Case: the relay's `send` and the gate both read one record. Each caller keeps its own answer to a record that does not read: the relay gets nil from the reader and posts everything, the gate falls back to the Slack check.
- **D4 — partly met.**
  - Case: the link is up, but B's hub daemon for the receiving shortname is down.
  - The message comes back `bridge-unsettled`, and the way forward names `lym peer list`, which shows the link up. The operator is left with no step that helps. See F1.
- **D5 — partly met.**
  - Case: an operator without Slack reads `lym creel post --help`.
  - The help text still says a post needs the slack button on. See F3.

**Findings**

- **F1 — MEDIUM, design, `_lym/discussion/decision-record.md` D4 (lines 64-68)**
  - Summary: when a message comes back unsettled while the link is up, D4's way forward still gives no step to take.
  - Mechanism: `PeerMail.Deliver` returns an error, and so sends no answer, when a hub's daemon is not reached or no live hub has the receiving shortname. The link offers the letter again each minute until the hour returns it as `MachineUnsettled`.
  - Wording: the way forward then reads "check that this hub's slack relay runs and that a slack button of this hub is on", plus D4's "check with `lym peer list` that the link is up". On a machine without Slack, both checks pass or don't apply, and neither names the receiving machine's hub or daemon.
  - Evidence: `internal/creelcli/peermail.go` Deliver doc and body ("An error is a daemon or a record of hubs that gave no answer, and so is a shortname no live hub reads"), `internal/creelengine/machinemail.go:262-263`, `internal/creelengine/machinemail.go:136-152` (the hour return in `TakeMachineOutbound` and `returnDueMachineLocked`).
- **F2 — LOW, design, `_lym/discussion/decision-record.md` D2 (lines 47-48)**
  - Summary: "no link carrying mail" also covers a machine that is already approved but whose meeting is not linked or not mail-taking. For that case the refusal's step `lym peer approve` is wrong; checking with `lym peer list` that the link is up is the step to take.
  - Mechanism: a meeting is recorded with `Linked: false` after approval whenever no link is held, for example when the peer is offline or has closed the link.
  - Evidence: `lymnet/peerservice/link.go:157-160` and `lymnet/peerservice/link.go:228-230`, where `dropLink` records the meeting as closed.
- **F3 — LOW, consistency, `_lym/discussion/decision-record.md` D5 (lines 74-77) and Scope (lines 16-18)**
  - Summary: once D1 lands, the post verb's help text is false, and neither D5 nor Scope lists it. The text reads "only an orch with its slack button on posts to one".
  - Effect: the help still tells an operator without Slack that the button is needed, which is the outcome D5 exists to prevent.
  - Evidence: `internal/creelcli/cli.go:374-375`.

**Tool calls**

1. `internal/hubgeom/slackgeom.go` `SlackGeometry`, `internal/creelengine/reply.go:20-50` and `SendingMachine` writers: the manifest had neither the gate's geometry read nor the reply route's machine source.
2. `internal/hubgeom/slackgeom.go` `SlackMachine` and `reply.go` `relayReplyCheck`: to see what the geometry reads on a machine without Slack, and whether the reply path has a Slack check before the gate.

I created no throwaway repository.
