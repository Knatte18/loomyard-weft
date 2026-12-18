# Send creel machine mail over a peer link, with Slack as fallback

Creel mail to an orch of another machine now has two carriers.
The peer service in `lymnet/peerservice` carries it over an open peer link to a machine that takes mail.
The Slack relay in `internal/slackengine` carries it to every other machine, and stays the route that reaches all of them,
such as a machine outside the tailnet or one whose link is down.
The relay is not retired.

## What changes

- **Wire.**
  `lymnet/farmwire` gains the frames `FramePeerMail` and `FramePeerMailAck`, the `PeerMail` and `PeerMailAck` payloads, and a `Mail` flag on `PeerLink`.
  A side sets `Mail` to say it takes letters and answers each; no letter goes to a side that never sets it.
- **Peer service.**
  `lymnet/peerservice/mail.go` adds the `MachineMail` interface, which the host implements with `Outbound`, `Settle` and `Deliver`.
  Each open link whose peer takes mail polls for letters (2 s after a round that did work, doubling to 30 s when idle).
  It resends a letter unanswered for a minute, and rate-limits the peer's letters and answers with their own bucket.
  The meeting record now says whether a link carries mail.
  The reader credits the time a host call blocks it to every rate of the link, not only offers and links.
- **Creel.**
  `internal/creelengine` accepts a second carrier program, `<shortname>:PEER`, for take, report, settle and deliver, next to `<shortname>:SLACK`.
  Both carriers are handed every pending message; the first to settle it wins, and the second settle is a no-op.
  A message the receiving creel refused over a link is returned with a reason led by `peer-refused`,
  and a later relay settle does not turn it back into a delivery.
  `internal/creelcli/peermail.go` is the host side of `MachineMail` over the creel verbs.
- **Relay.**
  `internal/slackengine/bridgeout.go` leaves a message to a machine an open mail link reaches for two minutes before it posts it itself.
  A meeting record that does not read means the relay posts everything, as before.
- **Stand-in and docs.**
  `lymnet/testkit/netkit` gets a stand-in `MachineMail`, pinned to the carrier by a contract test.
  The package docs and the patterns for addressing, the network module and test stand-ins describe the second carrier.
  The network-module rule now says lym reaches `lymnet` through its API and its interfaces, since a third interface crosses.

## Design decisions

- **Stored once.**
  A message both carriers bring is stored once, keyed on sender address and sending id.
  The two carriers report different post times for one message: the link passes the sender's, the relay the Slack timestamp.
  `DeliverMachine` therefore treats a repeat as the same message unless its post time is over two hours (`repeatPostTimeBound`) from the held one.
  Dropping the comparison would let a sender whose ids restart lose a new message with the same receiver, reply-to and body, so it stays as a wide bound.
- **Fallback.**
  The relay waits only for links the meeting record shows as linked and mail-taking.
  A stale record delays a message by the two-minute handover and sends it wrong nowhere.

## To check by hand

- Peer-link mail still needs the orch's Slack button and the daemon's Slack bridge,
  because `SendReady` in `internal/creelcli/slackbridge.go` gates every cross-machine post.
  Two linked machines without Slack exchange no creel mail.
  The gate is unchanged, so a link still does not carry mail between machines that have no Slack.
- The post-time bound in `DeliverMachine` (`internal/creelengine/machineinbound.go`) replaced an exact post-time match.
  Check that the two-hour bound is the right trade against a sender reusing an id.
- The relay reads its copy of a body through `inboundText` in `internal/slackengine/inbound.go`, which reduces `<url|label>` to the URL, while a link hands creel the body as posted.
  If Slack rewrites a bare domain or mail address in a posted message into such a link, the two bodies differ and the second copy is refused as an id clash.
  No test shows what Slack returns for such text:
  send one between two machines over the relay and compare what arrives.
- The `pattern/PATTERN-network-module.md` Rule line and its `PATTERN.md` entry say "its interfaces" in place of "two interfaces";
  check that no other text still counts the interfaces.

## Merge danger

**Door:** one-way
**Blast radius:** creel
