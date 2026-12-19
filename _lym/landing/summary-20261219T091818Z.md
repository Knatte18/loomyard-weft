# Let creel machine mail pass the send gate over a peer link

Two machines joined by an open peer link that carries mail now exchange creel mail between their orchs even when neither has Slack set up.
Until now every post or reply to `<machine>::<name>` had to pass the Slack readiness check, so the peer-link carrier carried no mail between machines without Slack.

## What changes

- **Send gate.** `MachineBridge.SendReady` now takes the receiving machine as well as the orch.
  A post passes it with the address's machine, and a reply with the machine the answered message came from.
  When the peer service's meeting record shows that machine linked and taking mail, the hub's orch or a beam's orch passes with no slack button, no Slack token and no hub Slack setup.
  From the Slack geometry the gate then reads only the hub's shortname.
  With no such link, or a meeting record that does not read, the Slack readiness check decides as before.
  Every other check of a post across machines still runs: the address parse, the receiver being an orch, the line cap, the tented sender's daily budget and the receiving side's checks.
- **One rule for "a link carries mail".** `peerservice.Meeting.CarriesMail` (linked and mail on) is called by both the send gate in `internal/creelcli/slackbridge.go` and the relay's handover in `internal/slackengine/bridgeout.go`.
  So the gate cannot pass a post that the relay then fails to leave to the link, and the relay cannot leave a post to a link the gate did not count.
- **Refusals name both routes.** A Slack-route refusal reached with no mail-carrying link keeps its Slack step and adds the peer-link step that the receiving machine's meeting state calls for:
  - with no meeting, or one whose other side does not approve this machine: `lym peer approve` on each side, or `lym peer join <machine>`;
  - with a meeting the other side approves but no link: `lym peer approve` here, `lym peer start` there, or `lym peer join` and then `lym peer start` here;
  - with a link that takes no mail: update lym on both machines and restart an old peer service;
  - with a record that does not read: the read error.

  The refusal of a sender that is neither the hub's orch nor a beam's orch applies on both routes and no longer mentions a slack button.
- **Returned and held messages.** The way forward for a machine message no carrier settled, and for a relay hold of `button-off`, now also names the peer link.
  It says to run `lym peer join <machine>` and then `lym peer start` if the peer service is not started, and to check the link with `lym peer list`.
  It gives the step for each link state, and when the link is up it says to ask the receiving machine's operator to check the addressed hub and its creel daemon.
- **`lym peer list`** shows each approved peer's `linked` and `mail` state from the meeting record, false with no meeting.
  A record that does not read is reported under `meetings_error`, and the rest of the list is still shown.
- **Wording.** The creel and slackengine package docs, the `Options.Bridge` and `bridge` field comments, the post verb's help and the Across machines rule in `pattern/PATTERN-agent-addressing.md` no longer say that machine mail needs Slack.
  They describe the daemon's machine bridge, which every daemon has, and the two routes.

## Design decisions

- An open, mail-carrying link replaces the slack button and Slack setup as the gate because a link exists only after the operator ran `lym peer approve`, with its pairing code, on each machine, and both sides take mail.
  So the link stands for the operator's consent on both machines.
- No liveness check of the peer service is added.
  A meeting record left linked after a crash, or after a `lym peer revoke` while the peer service was down, keeps the gate open to that machine until the service meets the peer again.
  This is accepted because each post it lets through is an ordinary pending machine message.
  The relay still checks it per message after its two-minute handover: button on and `lym approve`, otherwise it holds or reports it.
  A message nothing carries comes back to its sender at the outbound hour with the way forward above.
- Each caller of the shared rule keeps its own answer to a record that does not read: the relay posts everything itself, and the send gate falls back to the Slack readiness check.
- The way forward of a returned message is fixed text, because no meeting record is read at return time, so it lists the step for every link state.
- The receiving side, `Store.DeliverMachine`, reads no Slack state and is unchanged.

## Tests

- `TestSlackBridge` (`internal/creelcli/slackbridge_test.go`) gains rows for:
  - a link carrying mail on a machine with no Slack and the button off, for the hub's orch and a beam's orch;
  - a pair's orch refused despite the link, with no slack button named;
  - a link that takes no mail;
  - a mail-carrying link to another machine only;
  - an approving meeting that is not linked;
  - an unreadable record.

  Each refusal row asserts both the Slack step and the link step.
- `TestCreelCLI` gains a row whose daemon runs a real `slackBridge` built by `newSlackBridge` over the hubforge hub, which has no Slack, with a meeting record written by `peerservice.RecordMeeting`.
  A post to the linked machine is journaled, and a post to an unlinked one is refused.
  A reply to mail delivered from the linked machine is journaled, and a reply to mail from an approving but unlinked machine is refused.
- The `lym peer list` assertion in `internal/peercli/cli_test.go` now checks the `linked` and `mail` fields.

The packages build and vet clean.
The new and changed tests were not run in this session.

## To check by hand

- On two machines with an open peer link and no Slack, post from the hub's orch to `<machine>::<shortname>:orch` and confirm it arrives.
  Then stop one peer service and confirm the refusal and the returned-message notice name the link steps.

## Merge danger

**Door:** two-way
**Blast radius:** creel
