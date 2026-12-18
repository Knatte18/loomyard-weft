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
- The wording of the refusals and docs that say mail across machines needs Slack or "the Slack bridge":
  `internal/creelengine/crossmachine.go`, `internal/creelengine/doc.go`, `internal/slackengine/doc.go` where it speaks of machine mail,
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

### D2 — Refusals name the route a sender can take

Every Slack-route refusal reached with no link carrying mail to the receiving machine, whether the button is off or Slack is not set up, names both ways forward:
the Slack step it names today, and a peer link to that machine through `lym peer approve`.
The refusal of a sender that is neither the hub's orch nor a beam's orch applies on both routes, so it names no slack button:
it says only the hub's orch or a beam's orch posts to another machine, and keeps its way forward, asking such an orch to post it.

Rationale: an operator without Slack otherwise reads only a Slack step as the way forward, though a link now carries the mail.

### D3 — One reader of the machines a link carries mail to

The rule "a meeting linked and mail-taking means a link carries mail to that machine" lives in one function, and both the send gate and the relay's handover in `internal/slackengine/bridgeout.go` call it.
The plan places it where both can reach it within `PATTERN-network-module`: lym reaches `lymnet` only through its API.
Each caller keeps its own answer to a record that does not read: the relay posts everything, and the send gate falls back to the Slack readiness check.

Rationale: two copies of the rule would let the gate pass a post the relay then does not hand over, or the reverse.

### D4 — A held or returned machine message names the link too

The way forward a held or returned machine message names, for a message no carrier settled and for a relay hold of `button-off`, also names the peer link:
check with `lym peer list` that the link to the receiving machine is up, next to the Slack step it names today.
The other hold reasons keep their wording.

Rationale: a message D1 let through on the link route comes back unsettled, or held `button-off` by the relay, when the link drops; a way forward naming only Slack sends the operator to a route the post never needed.

Bound: wording only; when a message is held or returned does not change.

### D5 — Wording that ties machine mail to Slack is corrected

The refusals and docs that say a daemon takes no mail across machines "without the Slack bridge", or that only an orch with a slack button posts across machines, say what holds after D1:
the seam `creelengine.MachineBridge` is the daemon's machine bridge, every daemon `lym creel` starts has it, and a delivery reads only this machine's names through it.
The Across machines rule in `pattern/PATTERN-agent-addressing.md` says that an orch of the hub or a beam posts and replies, over a link that carries mail to the machine without Slack, and otherwise with its slack button on and Slack set up.
The `PATTERN.md` overview line of `PATTERN-agent-addressing` keeps its text.

Rationale: the old wording would send an operator to set up Slack for a route that no longer needs it.

## Constraints

- Delivery reads no Slack state: `creelengine.Store.DeliverMachine` calls only `Names` on the bridge, which `newSlackBridge` in `internal/creelcli/slackbridge.go` wires to `machinename.Names`, and `internal/creelcli/daemon.go` wires that bridge into every daemon it starts.
  The entry's second half, delivery in a daemon without the Slack bridge, therefore needs no behaviour change, only the wording of D5.
- The hub's Slack geometry `SendReady` reads first builds file paths only and reads no token or setup file, so it reads on a machine without Slack.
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

- A meeting record can show a link the peer service no longer holds, such as after the service died without recording the close.
  A post then passes the gate, no carrier settles it, and it comes back to its sender at the outbound hour with D4's way forward.
  The bound is that hour; nothing is sent wrong.

## Acceptance criteria

- D1: with the meeting record showing the receiving machine linked and mail-taking, the bridge answers ready for the hub's orch on a machine with no Slack tokens, no hub Slack setup and the button off. A row in `TestSlackBridge` in `internal/creelcli/slackbridge_test.go`, tier 0, with the meeting written through the peer service's record writer.
- D1: with a meeting linked but not mail-taking, with no meeting for the machine, and with a record that does not read, the bridge answers the Slack readiness check's refusal. Rows in the same table, tier 0.
- D1: a sender that is neither the hub's orch nor a beam's orch is refused even when a link carries mail to the machine. A row in the same table, tier 0.
- D1: a post and a reply across machines hand the gate the receiving machine: the original's sending machine for a reply, the address's machine for a post. Rows in the existing cross-machine post and reply tests of `internal/creelengine`, tier 0, with the `creelfake` bridge recording the machine it was asked about.
- D2: each Slack-route refusal with no link names `lym peer approve`, and the refusal of a sender that is no hub or beam orch names no slack button. Asserted in the refusal rows of `TestSlackBridge`, tier 0.
- D3: the relay's handover and the send gate read the same machines from one meeting record; the existing handover tests of `internal/slackengine` keep passing against the shared reader, with no new test.
- Review: D4's way forward for an unsettled message and for a `button-off` hold in `internal/creelengine/machinemail.go` names `lym peer list` next to the Slack step.
- Review: D5's wording in `internal/creelengine/crossmachine.go`, `internal/creelengine/doc.go`, `internal/slackengine/doc.go` and the Across machines rule of `pattern/PATTERN-agent-addressing.md` says a link carries mail without Slack and the relay needs the button and Slack setup.
