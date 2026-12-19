# creel: send machine mail over a peer link without Slack

Two machines joined by an open peer link that takes mail can now exchange creel mail between their orchs with no Slack on the sending machine.
Until now every post or reply to `<machine>::<name>` had to pass the Slack readiness check, so the link carried nothing between machines without Slack.

## What changes

- `MachineBridge.SendReady` takes the receiving machine:
  the address's machine for a post, the original message's sending machine for a reply.
- When the peer service's meeting record shows that machine linked and taking mail,
  the hub's orch or a beam's orch posts with the slack button off and no Slack tokens or hub setup.
  Without such a link the Slack checks apply as before.
- A Slack refusal now also names the peer-link step that the meeting record calls for.
  The refusal of any other orch no longer mentions a slack button.
- A message that no carrier settled (`bridge-unsettled`), or one the relay held as `button-off`,
  names the peer-link steps next to the Slack one.
  The other reasons keep their wording.
- `lym peer list` shows `linked` and `mail` for each approved peer, and `meetings_error` when the meeting record does not read.
- `peerservice.MailMachines` is the one rule for which machines a link carries mail to,
  used by the send check and the Slack relay's handover.
- Help text, the orch's Slack role text, package docs and `PATTERN-agent-addressing` describe the two routes.
  In `lym creel post --help`, the note on `--expect-reply` moved into the flag usage, to fit the help's length cap.
- The peer service's meeting tests wait for each listener and each round of dials,
  through a `roundEnded` hook on `Discovery` that only tests set.

## Design decisions

- The link replaces the button and the Slack setup because the operator approved each machine on the other with `lym peer approve`.
  The sender must still be the hub's orch or a beam's orch, the receiver an orch,
  and the other checks of a post across machines still run.
- A meeting record that does not read counts as no link for the send check, while the relay then posts all machine mail.
- A record can keep showing a link that no longer runs, after a crash or power loss,
  or a `lym peer revoke` while the local peer service is down.
  Posts to that machine are then accepted, and one that no carrier settles returns at the outbound hour.
  This is accepted: the check does not probe whether the peer service is alive.
- The Slack relay still carries only mail that passes its own checks:
  a message posted over the link is not relayed for an orch whose button is off.

## Check by hand

- No test joins two real machines without Slack: post from one orch to the other over a live link, and reply.

## Merge danger

**Door:** two-way
**Blast radius:** creel
