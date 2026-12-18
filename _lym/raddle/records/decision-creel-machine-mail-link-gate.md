# Decision record — creel machine mail over a peer link without Slack

## Goal

Two machines that an open, mail-carrying peer link joins exchange creel mail between their orchs even when neither has Slack set up.
Today every post or reply to `<machine>::<name>` must pass the Slack readiness check `SendReady` in `internal/creelcli/slackbridge.go`, so the peer-link carrier that commit `3d6c0fa12` added carries no mail between machines without Slack.
This task designs the send gate for the link route: who may post across machines when a link, not Slack, carries the message.

## Scope

In:

- The send-side gate of a post and of a reply to an orch of another machine, in `internal/creelengine/crossmachine.go` and its bridge in `internal/creelcli/slackbridge.go`.
- One shared reader of which machines an open peer link carries mail to, used by the send gate and by the Slack relay's handover in `internal/slackengine/bridgeout.go`.
- The way forward a held or returned machine message names, in `internal/creelengine/machinemail.go`.
- The meeting record's `linked` and `mail` state per approved peer in the output of `lym peer list`, in `internal/peercli/list.go`, read through `peerservice.ReadMeetings` and leaving the record as it is (D4).
- The wording of the refusals, help and docs that say mail across machines needs Slack or "the Slack bridge":
  `internal/creelengine/crossmachine.go`, `internal/creelengine/doc.go`, `internal/slackengine/doc.go` where it speaks of machine mail,
  the post verb's help in `internal/creelcli/cli.go`, the field comments of `Options.Bridge` in `internal/creelengine/server.go` and of `bridge` in `internal/creelengine/pool.go`,
  and the Across machines rule in `pattern/PATTERN-agent-addressing.md`.

Out:

- The receiving side's checks in `creelengine.Store.DeliverMachine`, which read no Slack state (Constraints).
- The Slack relay's own checks per message (button, `lym approve`, channels); the relay stays the fallback carrier as it is.
- The peer service, the link protocol, the meeting record's format and the peer approval.

## Decisions

### D1 — A link that carries mail replaces Slack readiness on the send gate

The send gate learns the receiving machine.
When the peer service's meeting record shows a link to that machine that is linked and carries mail on both sides, a post or reply from an orch passes the gate on two checks alone:
the sender is the hub's own orch or a beam's orch, as the slack-button check names them today, and the receiver is an orch.
On that route the gate takes from the hub's Slack geometry only the hub's shortname, and reads neither the slack button's state nor any Slack token or setup of the machine or hub.
With no such link, the gate is the Slack readiness check as it stands.
Both `postMachine` and `replyAcrossMachinesLocked` in `internal/creelengine/crossmachine.go` hand the gate the receiving machine, so a reply to a message a link brought passes the same way.

Rationale: the slack button and the Slack setup were the gate because Slack was the one carrier.
A link opens only when the operator approved each machine on the other with `lym peer approve` and its pairing code, and its two sides both take mail, so the link is the operator's consent on both machines.

Bound: the gate skips the button and the Slack setup only for a machine the meeting record shows linked and mail-taking at the moment of the post.
It lets through only an orch of the hub or of one of its beams, only to an orch, and every other check of a post across machines still runs:
the address parse, the line cap, the tented sender's daily budget and the receiving side's checks.
A record that does not read counts as no link, so the Slack readiness check decides.
A record left showing a link that the peer service no longer holds keeps the gate open to that machine without limit (Open risks).
This is accepted.
Each post it lets through is an ordinary pending machine message that the relay's own checks still govern after its two-minute handover:
on a machine whose relay runs, with the button on and the receiving machine approved with `lym approve`, the relay posts it;
otherwise it comes back to its sender at the outbound hour with the way forward of its hold or D4's, so nothing is sent wrong.
No check of the peer service's liveness is added to the gate, because the acceptance above already bounds each post at its hour;
the record is read as it stands.
A `lym peer revoke` of the peer while this machine's peer service is down leaves the record linked too,
since only a running service ends a link on a withdrawn approval (`stillApproves` in `lymnet/peerservice/link.go`),
so the gate stays open to that machine until the service meets it again.
This is accepted for the same reason: no carrier delivers a letter over a link that does not run, and the relay checks `lym approve` per message.

### D2 — Refusals name the route a sender can take

Every Slack-route refusal reached with no link carrying mail to the receiving machine, whether the button is off or Slack is not set up, names the Slack step it names today.
Beside it, it names the link step that what the meeting record shows for the receiving machine calls for:

- with no meeting, or a meeting whose other side does not approve this machine:
  the operator runs `lym peer approve` at a terminal on each machine that does not yet approve the other,
  here when `lym peer list` lists no approval of `<machine>`,
  and on `<machine>` for this machine unless `<machine>` already approves it, which this machine cannot read without a meeting;
  when this machine already approves it, `lym peer join <machine>`, which names whether this machine's peer service is started
  and whether this machine discovers or needs the token flow;
- with a meeting the other side approves that is not linked, such as a peer that is off, a peer service stopped on either side, or a peer this machine does not approve:
  the operator runs `lym peer approve <machine>` at a terminal here when `lym peer list` lists no approval of that machine;
  otherwise have that machine on and its peer service started with `lym peer start` there,
  and this machine's own peer service started, through `lym peer join <machine>` and then `lym peer start` here when it reports `not started` (D4);
- with a meeting linked but not taking mail: the record holds one `mail` flag for both sides, so it cannot name the side that carries no mail;
  update lym on both machines, and restart a peer service whose binary predates peer mail:
  no lym verb restarts a running one, so the operator stops it, through its unit or its process, and runs `lym peer start`;
- with a record that does not read: the read error, with fixing what it names and posting again as the way forward.

`lym peer join` and `lym peer start` refuse inside a tent, so a tented sender asks the operator to run them (D4).

The refusal of a sender that is neither the hub's orch nor a beam's orch applies on both routes, so it names no slack button:
it says only the hub's orch or a beam's orch posts to another machine, and keeps its way forward, asking such an orch to post it.

Rationale: an operator without Slack otherwise reads only a Slack step as the way forward, though a link now carries the mail.

### D3 — One reader of the machines a link carries mail to

The rule "a meeting linked and mail-taking means a link carries mail to that machine" lives in one function, and both the send gate and the relay's handover in `internal/slackengine/bridgeout.go` call it.
The plan places it where both can reach it within `PATTERN-network-module`: lym reaches `lymnet` only through its API.
Each caller keeps its own answer to a record that does not read: the relay posts everything, and the send gate falls back to the Slack readiness check.

Rationale: two copies of the rule would let the gate pass a post the relay then does not hand over, or the reverse.

### D4 — A held or returned machine message names the link too

The way forward a held or returned machine message names, for a message no carrier settled and for a relay hold of `button-off`, also names the peer link, next to the Slack step it names today:
run `lym peer join <machine>`, whose `peer_service` field reads `running` when a service runs under its unit or holds its lock outside one,
and `started` when the verb started one;
where no unit can be used or the unit is not loaded, the verb starts one and reads `started` whether or not one already ran.
A `not started` field means `lym peer start` here, run from a shell outside any tent.
`lym peer join` and `lym peer start` refuse inside a tent (`internal/peercli/join.go:30-33`, `internal/peercli/start.go:95-97`),
so a tented orch asks the operator to run them.
Then check with `lym peer list` that the link to the receiving machine is linked and takes mail;
when it shows the link not linked or not taking mail, take the step D2 names for that meeting state,
reading from `lym peer join <machine>` whether the other side approves this machine.
The way forward is fixed text, written when no record is read, so it lists D2's steps for each of those states;
when it is linked and takes mail, ask the operator of the receiving machine to check that the hub whose shortname the address names is live there and its creel daemon runs.
A record a dead peer service left linked passes both checks while the peer stays off (Open risks),
and the third step, the receiving machine's operator, finds that cause.
`lym peer list` gains, per approved peer, the meeting record's `linked` and `mail` state, read through `peerservice.ReadMeetings`, so that check shows the link.
The other hold reasons keep their wording.

Rationale: a message D1 let through on the link route comes back unsettled, or held `button-off` by the relay, for one of two causes:
the link dropped, or the link held while the receiving machine's `PeerMail.Deliver` gave no answer, so the link offered the letter again until the hour.
A way forward naming only Slack sends the operator to a route the post never needed, and one naming only the link leaves the second cause without a step.

Bound: the wording, and the two fields `lym peer list` gains; when a message is held or returned does not change.

### D5 — Wording that ties machine mail to Slack is corrected

The refusals and docs that say a daemon takes no mail across machines "without the Slack bridge", or that only an orch with a slack button posts across machines, say what holds after D1:
the seam `creelengine.MachineBridge` is the daemon's machine bridge, every daemon `lym creel` starts has it, and a delivery reads only this machine's names through it.
The field comments of `Options.Bridge` in `internal/creelengine/server.go` and of `bridge` in `internal/creelengine/pool.go` say the same of the daemon's machine bridge.
The post verb's help in `internal/creelcli/cli.go`, which now says that only an orch with its slack button on posts to an orch of another machine,
says that the hub's or a beam's orch posts to one, over a link that carries mail to that machine without Slack, and otherwise with its slack button on and Slack set up.
The Across machines rule in `pattern/PATTERN-agent-addressing.md` says that an orch of the hub or a beam posts and replies, over a link that carries mail to the machine without Slack, and otherwise with its slack button on and Slack set up.
The `PATTERN.md` overview line of `PATTERN-agent-addressing` keeps its text.

Rationale: the old wording would send an operator to set up Slack for a route that no longer needs it.

## Constraints

- Delivery reads no Slack state: `creelengine.Store.DeliverMachine` calls only `Names` on the bridge, which `newSlackBridge` in `internal/creelcli/slackbridge.go` wires to `machinename.Names`, and `internal/creelcli/daemon.go` wires that bridge into every daemon it starts.
  The entry's second half, delivery in a daemon without the Slack bridge, therefore needs no behaviour change, only the wording of D5.
- `hubgeom.SlackGeometry` in `internal/hubgeom/slackgeom.go`, which `SendReady` reads first, resolves the per-user directories, reads the hub's shortname through `CreelGeometry`, the running binary's path and the machine's name, and builds the Slack file paths.
  It reads no token or setup file, so it reads on a machine without Slack;
  it fails only on a per-user directory that does not resolve, a hub with no recorded shortname, or a binary path or machine name that does not read.
- `PATTERN-test-stand-ins` admits no new row on the `creelfake` bridge for this change: the bridge creelengine is handed in production is creelcli's `slackBridge` (`internal/creelcli/daemon.go`), so the post and reply row runs in creelcli.
- `runList` in `internal/peercli/list.go` lists peers from `peerengine.ReadRecord` with `"link": "approved here"` and calls no meeting reader, so `lym peer list` shows no link state before D4.
- `PeerMail.Deliver` in `internal/creelcli/peermail.go` returns an error for a daemon not reached and for a shortname no live hub reads;
  the link then sends no answer and offers the letter again, so a message can come back unsettled while the link stays up (D4).
- The meeting record is the peer service's, read through `lymnet/peerservice/meeting.go`; a meeting is linked only when both sides approve, and mail-taking only when both sides set `Mail`.
  A link closing records its meeting as closed.
- The fallback stays as it is: a post that passed on the link route is an ordinary pending machine-outbound message that both carriers are handed;
  the relay leaves it to the link for its two-minute handover, then reports `button-off` for an orch whose button is off and holds `peer-unapproved` for a machine no `lym approve` approved, so it posts nothing the Slack route would refuse;
  a message no carrier settles comes back to its sender at the outbound hour.
  The operator ruled on 2026-12-17 that the relay is never retired for machine mail.
- The tented sender's daily budget, `creel.tented_slack_daily_bytes`, counts a post to `<machine>::<name>` on either route, as `PATTERN-tent-exits` words it.
- Trust on the receiving side is unchanged: a link letter's sender is stamped trusted when it is an orch, and a link exists only between machines the operator approved with `lym peer approve`.
  The link approval is machine-wide: link mail is delivered to any live hub of the receiving machine, as since commit `3d6c0fa12`, and no per-hub mail grant is added.
- `PATTERN-network-module`: lym reaches `lymnet` only through its API and its interfaces; D3's reader is called through that API.
- `PATTERN-refusal-way-forward`: every refusal D1, D2 and D4 touch names its way forward.
- `PATTERN-agent-addressing`: its background rule changes as D5 says; its overview line in `PATTERN.md` does not.

## Auto-mode assumptions

- The slack button's state does not gate the link route, since a machine without Slack has no button to press (D1).
- An unreadable meeting record never opens the gate (D1, D3).

## Open risks

- A meeting record can show a link the peer service no longer holds.
  Only `link` and `dropLink` in `lymnet/peerservice/link.go` (lines 153-191 and 221-234) write a meeting,
  and neither `Discovery.Run` (`lymnet/peerservice/discovery.go:156`) nor `RunPeerService` (`lymnet/farmserve/peerservice.go`) resets the record at start.
  After a crash, an OOM kill or a power loss the record shows the link until the service meets that peer again, without limit when the peer stays off or this machine runs no discovery.
  On a machine without Slack every post to that machine then passes the gate and comes back to its sender at the outbound hour instead of being refused at the post.
  A `lym peer revoke` of the peer while this machine's peer service is down leaves the record linked the same way,
  since only a running service ends a link on a withdrawn approval (`stillApproves` in `lymnet/peerservice/link.go`),
  until the service meets that peer again.
  D1's Bound accepts both.

## Acceptance criteria

- D1: with the meeting record showing the receiving machine linked and mail-taking, the bridge answers ready for the hub's orch on a machine with no Slack tokens, no hub Slack setup and the button off. A row in `TestSlackBridge` in `internal/creelcli/slackbridge_test.go`, tier 0, with the meeting written through the peer service's record writer.
- D1: with a meeting linked but not mail-taking, with a record holding a linked, mail-taking meeting for another machine only, and with a record that does not read, the bridge answers the Slack readiness check's refusal with D2's link step for that state. Rows in the same table, tier 0.
- D1: a sender that is neither the hub's orch nor a beam's orch is refused even when a link carries mail to the machine. A row in the same table, tier 0.
- D1: a post and a reply across machines hand the gate the receiving machine: the original's sending machine for a reply, the address's machine for a post. One row in `TestCreelCLI` in `internal/creelcli/cli_test.go`, tier 1, whose rig passes a real `slackBridge` into `creelengine.Options`: its geometry and beams seams are the ones `newSlackBridge` fills over the rig's hubforge hub, which has no Slack token or setup, so no hand-written `slackengine.Geometry` stands in for `hubgeom.SlackGeometry`; its meeting-record seam reads a record written with `peerservice.RecordMeeting`. With the receiving machine's meeting linked and mail-taking, the hub orch's post to `<machine>::ly:orch` is journaled; with a linked, mail-taking meeting for a machine other than the addressed one only, the same post is refused with the Slack readiness refusal. A reply to a message a carrier program's client delivered through `DeliverMachine` from a machine whose meeting is linked and mail-taking is journaled, and a reply to one delivered from a machine whose meeting is not linked, while the record holds a linked, mail-taking meeting for another machine, is refused with the Slack readiness refusal.
- D2: each Slack-route refusal with no link names the link step its meeting state calls for: with no meeting or one whose other side does not approve, the operator's `lym peer approve` at a terminal on each machine that lacks the approval, or `lym peer join <machine>` when this machine already approves it; for a meeting not linked, the operator's `lym peer approve` here, `lym peer start` there, or `lym peer join <machine>` and then `lym peer start` here; for a meeting linked but not taking mail, a lym update on both machines and a stop and `lym peer start` of a peer service whose binary predates peer mail; for a record that does not read, the read error for a record that does not read; the refusal of a sender that is no hub or beam orch names no slack button. Asserted in the refusal rows of `TestSlackBridge`, tier 0, the D1 rows included.
- D3: the relay's handover and the send gate read the same machines from one meeting record; the existing handover tests of `internal/slackengine` keep passing against the shared reader, with no new test.
- Review: D4's way forward for an unsettled message and for a `button-off` hold in `internal/creelengine/machinemail.go` names, next to the Slack step, `lym peer join <machine>` to check that this machine's peer service runs and `lym peer start` here when it reads `not started`, both run from a shell outside any tent, `lym peer list` to check that the link is linked and takes mail, D2's steps for each state when it is not, and, when it is, asking the receiving machine's operator to check that the addressed hub is live there and its creel daemon runs; `lym peer list` prints each approved peer's `linked` and `mail` state.
- Review: D5's wording in `internal/creelengine/crossmachine.go`, `internal/creelengine/doc.go`, `internal/slackengine/doc.go`, the post verb's help in `internal/creelcli/cli.go`, the `Options.Bridge` and `bridge` field comments in `internal/creelengine/server.go` and `internal/creelengine/pool.go`, and the Across machines rule of `pattern/PATTERN-agent-addressing.md` says a link carries mail without Slack and the relay needs the button and Slack setup.
