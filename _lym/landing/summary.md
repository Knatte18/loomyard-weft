# Carry creel machine mail over peer links, Slack relay as fallback

Creel mail between the orchs of two machines used to go through the Slack relay alone.
It now goes over the peer service's link when a link reaches the other machine and both sides take mail.
The Slack relay stays the route that reaches every machine, such as one outside the tailnet or one whose link is down,
and it posts any message a link has not carried within two minutes of its post.

## What changes

- **Wire (`lymnet/farmwire`).** Two new frame types: `FramePeerMail` (28) carries one letter and `FramePeerMailAck` (29) its answer.
  `PeerLink` gains `mail`, which says the sender takes letters.
  A side sends letters only to a peer that set it, since an older side ends a link at a frame type it does not know.
- **Link (`lymnet/peerservice`).** A `Discovery` with a `MachineMail` carries the host's letters over each open link.
  The link's writer sends every frame of its side, so no letter falls between the parts of a release.
  A round of mail sends the answers owed, then up to eight due letters.
  A letter is due once, and again after a minute unanswered.
  Rounds run when the link opens and when an answer is owed, at most once a second.
  Otherwise a round runs two seconds after one that sent anything, a wait an idle link doubles up to thirty seconds.
  The receiver hands each letter to its host and answers with the host's refusal, or none.
  A host that gives no answer gets none sent, so the sender sends the letter again.
  Letters and answers past a burst of 64 and 16 a second end the link.
  The meeting record gains `mail`, so other code can tell which links carry mail.
- **Creel (`internal/creelengine`).** `<shortname>:PEER` takes, reports on, settles and delivers machine mail as `<shortname>:SLACK` does.
  Both carriers are handed every pending message.
  The first settle of a message wins and the second changes nothing, and a delivery both carriers bring is stored once,
  by the existing dedupe on sender address and sending id.
  A message the other machine's creel refused over a link comes back with a reason led by `peer-refused`, quoting that refusal.
- **Slack relay (`internal/slackengine`).** The bridge sender reads the peer service's meeting record.
  It leaves a message to a machine an open, mail-carrying link reaches until the message is two minutes old.
  It then posts it as before if creel still holds it.
- **Carrier (`internal/creelcli`, `cmd/lym`).** `creelcli.PeerMail` implements `MachineMail` over the creel daemons of the live hubs.
  It signs as each hub's `PEER` program and calls only a daemon that runs, starting none.
  The `lym farm peer-service` mode gets it through the farm host's new `Mail` field.

## Design decisions

- The peer service's link is the carrier, not a gate-farm listener channel.
  The link is machine to machine and symmetric between approved peers, which machine mail between orchs needs.
  A farm link exists only per hub and only where one machine farms for the other.
- Trust over a link rests on the operator's `lym peer approve` with its pairing code.
  Only a link to an approved peer under its public key opens, and the sender address is formed from the link's peer name.
  Mail from an orch is stamped `(other machine, trusted orch)` as over the relay.
- Posting to another machine still needs what it needed before: an orch with its slack button on and Slack set up.
  The relay is the fallback for every message, so it must be ready whichever route carries it.
- Which carrier takes a message is decided by the carriers, not by creel.
  A stale meeting record, such as one a crashed peer service left claiming a link, delays a message by the two-minute handover alone.
  A message both carriers bring reaches the receiver once.
- The network module's tests stand in for lym's carrier with `netkit.StandInMachineMail`.
  `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` in `cmd/lym` holds the stand-in to `creelcli.PeerMail`.
  It runs over a real hub's creel daemon, in process, and checks which letters each takes and refuses.
  The stand-in's take and settle of outbound letters is held by review alone, as `PATTERN-test-stand-ins` now says.
- `PATTERN-agent-addressing`, `PATTERN-network-module` and `PATTERN-test-stand-ins` name the second route, the new interface and the new stand-in.

## To check by hand

- None of the new or changed tests has been run yet.
  They are the new rows of `TestStore_MachineOutbound`, `TestStore_MachineInbound` and `TestBridgeSend`,
  the `CarriesLettersBothWaysOverALinkAndSettlesEachAnswer` subtest of `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`,
  `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` and the frame pins in `lymnet/farmwire`.
- Between two real approved machines with the peer service running, post `lym creel post <machine>::<shortname>:orch "<text>"` from an orch.
  Check that it arrives within seconds with no bridge-channel post, then stop one side's peer service and check that the relay posts the next message after two minutes.

## Merge danger

**Door:** one-way
**Blast radius:** creel
