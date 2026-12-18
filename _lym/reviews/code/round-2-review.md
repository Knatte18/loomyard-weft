---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "The arbiter's ruling (Keep peerservice.MachineMail ... the fixer rewords \"its two interfaces\" in the Rule line of pattern/PATTERN-network-module.md and \"two interfaces\" in its PATTERN.md line to \"its interfaces\") is not carried out. Both lines still say two interfaces, and three cross into the module."
  - id: F2
    status: resolved
    answer: TestMachineMail_TheStandInAnswersAsTheCarrierDoes now posts two machine messages on the in-process daemon, compares both sides' Outbound for the peer and for another machine, settles both with and without a refusal and checks that neither hands the letters out again. The review-alone sentence is gone from both pattern backgrounds.
  - id: F3
    status: resolved
    answer: PeerMail.Deliver answers an unresolved shortname as no answer and keeps a shared shortname as a refusal; the contract row and the stand-in expect an error, and the peer-refused way forward no longer claims every route refuses.
  - id: F4
    status: resolved
    answer: takeLetter and takeAnswer time the host call and credit every rate through heldLink.creditBlocked, which the release case uses too.
  - id: F5
    status: resolved
    answer: PeerMail.Settle returns the daemon's refusal, so takeAnswer logs it.
  - id: F6
    status: open
    answer: "Held by the parent, and no added entry settles it. The ruling arbiter-r1-2b2ddd accepts the narrowing, but the held rule resolves a held finding only by an added entry's title, so it is carried with that ruling quoted."
  - id: F7
    status: resolved
    answer: SettleMachineDelivered leaves a message returned with a MachinePeerRefused reason, and the new TestStore_MachineOutbound row pins that no delivery is journaled and no late notice is sent.
  - id: F8
    status: resolved
    answer: link() now records Mail from the held link in the branch that opens no new link.
  - id: F9
    status: resolved
    answer: The farmwire package doc names the mail frames among those an open link carries.
  - id: F10
    status: resolved
    answer: The GoClient machine verbs, MachineOutbound and the link.go header now name a carrier, not the relay alone.
  - id: F11
    status: resolved
    answer: "The change description's blast radius reads machines."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: consistency
    location: pattern/PATTERN-network-module.md:8
    summary: "The Rule line of PATTERN-network-module still says lym reaches lymnet through its API and its two interfaces, and the PATTERN.md line (PATTERN.md:8) still says two interfaces. Three interfaces now cross into the module: farmjob.Jobs, peerservice.HubFacts and peerservice.MachineMail. The arbiter ruled this reword as fixer work and it did not land."
    fix: "Carry out ruling arbiter-r1-4d76c2 (the fixer rewords \"its two interfaces\" in the Rule line of pattern/PATTERN-network-module.md and \"two interfaces\" in its PATTERN.md line to \"its interfaces\"). In pattern/PATTERN-network-module.md line 8, replace \"lym reaches it through its API and its two interfaces\" with \"lym reaches it through its API and its interfaces\". In PATTERN.md line 8 (the PATTERN-network-module entry), replace \"lym reaches it only via its API and two interfaces\" with \"lym reaches it only via its API and its interfaces\". Change nothing else in either line."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/creelcli/peermail.go#Deliver
    summary: "A message both carriers bring is not stored once, as the creelengine package doc (internal/creelengine/doc.go:552-553), the change description and the PATTERN-agent-addressing rule claim. DeliverMachine (internal/creelengine/machineinbound.go:100) refuses a repeat whose post time differs as an id clash. PeerMail.Deliver hands creel the sending creel's post time (letter.Posted). The relay's reader hands it the Slack timestamp of the relay's post (slackMessageTime(message.TS), internal/slackengine/bridgein.go:286 and 357), and the bridge envelope carries no post time. The two always differ. So the second carrier's copy is refused with the id-clash refusal: through the relay, the receiving reader posts a refusal notice in the bridge channel telling the sender to post the text anew; through the link, the sender's hub settles the message returned as peer-refused if the relay has not settled it yet. The case the dedupe exists for, a link that dropped after the receiving hub took a letter but before its answer went back, followed by the relay posting it after the handover, takes this path. The creelengine row AMessageThePeerProgramDeliveredIsStoredOnceWhenTheRelayBringsItToo misses it because it delivers one machineMail value, with one post time, by both carriers."
    fix: "Make a repeat delivery that differs from the held one only in its post time count as the same message. In DeliverMachine (internal/creelengine/machineinbound.go:100), drop `!held.RemotePosted.Equal(mail.Posted)` from the id-clash condition, so a repeat whose receiver, reply-to and body match is answered with the held id. Then update the clash wording on that path (machineinbound.go:107 says \"with another receiver, reply-to, post time or body\") and the doc lines that list post time among the clash fields: DeliverMachine's own doc at machineinbound.go:48 and the creelengine package doc line \"A delivery that differs from the stored message in receiver, reply-to id, post time or body is refused as an id clash.\" In TestStore_MachineInbound (internal/creelengine/machinemail_test.go), make the row AMessageThePeerProgramDeliveredIsStoredOnceWhenTheRelayBringsItToo deliver the relay's copy with a Posted one minute later than the peer program's copy, so the row fails on today's code. The other way is to carry the sending creel's post time in the bridge envelope and have the reader pass it as Posted. That changes the Slack envelope another binary reads and is a one-way change, so it is not proposed here. Unverified: whether an existing row of TestStore_MachineInbound pins an id clash on post time alone; if one does, it changes with this fix, and that test change needs a Loosened-Check trailer on the fix commit naming this finding as the cause. Also unverified: that the edited row fails once the post-time comparison is restored."
  - id: F3
    carries: F6
    severity: LOW
    class: decision
    location: internal/creelcli/slackbridge.go#SendReady
    summary: Peer-link mail still needs the orch's slack button and Slack set up to post (SendReady), and the daemon's Slack bridge to deliver, so two linked machines without Slack exchange no creel mail. The parent ruled on this but recorded no added entry, so the held finding stays open.
    fix: "This is the parent's call, and the code needs no change for it. The parent's ruling arbiter-r1-2b2ddd says: Accept the narrowing that peer-link mail still needs the orch's slack button and the daemon's Slack bridge, so the trust gate on cross-machine posts stays as it is, with the follow-up filed as the board note creel-machine-ma-followup-2b2ddd. The choices are to accept the narrowing as ruled, or to let a post to a machine a mail-carrying link reaches pass SendReady without Slack readiness, with DeliverMachine taking a link's letter in a daemon that has no Slack bridge."
---

### [BLOCKING] The ruled reword of the network-module rule did not land

**Location:** `pattern/PATTERN-network-module.md:8`, and `PATTERN.md:8`

**Issue:** The arbiter's ruling on round 1's F1 keeps `peerservice.MachineMail` and tells the fixer to reword "its two interfaces" and "two interfaces" to "its interfaces".
Neither the round-1 fix commits nor the current tree make that change.
The Rule line still reads "lym reaches it through its API and its two interfaces", and the PATTERN.md entry still reads "lym reaches it only via its API and two interfaces".
The background's own list under `## What crosses into the module` names three interfaces: `farmjob.Jobs`, `peerservice.HubFacts` and the new `peerservice.MachineMail`.
The directive declares no PATTERN changes.
The ruling licenses this one reword, so I treat the ruling as the authority and carry the finding as fixer work, not as a parent decision.

### [BLOCKING] A message both carriers deliver is refused as an id clash, not stored once

**Location:** `internal/creelcli/peermail.go#Deliver`

**Issue:** The design relies on the receiving creel's dedupe on sender address and sending id to store once a message both routes bring.
The dedupe also compares the post time, and the two carriers hand creel different post times:
the link passes the sending creel's `Posted`, and the relay's reader passes the Slack message timestamp, since the bridge envelope has no post-time field.
So the second copy hits the id-clash refusal at `internal/creelengine/machineinbound.go:100`.
Through the relay, the receiving reader posts a bridge-channel notice that tells the sender to post the text anew, which leads to a duplicate.
Through the link, the refusal goes back as an answer, and the sending hub returns the message as peer-refused while the relay's settle is still pending.
In both cases the sender gets notices that contradict each other.
The new creelengine row passes because both of its deliveries use one `machineMail` value.
The `PATTERN-agent-addressing` rule ("stored once whichever carrier brings it") and the creelengine package doc state the same claim, so the fix makes the code match them.

### [LOW] Peer-link mail still needs Slack (held, carried)

**Location:** `internal/creelcli/slackbridge.go#SendReady`

**Issue:** This carries round 1's F6.
The ruling arbiter-r1-2b2ddd accepts the narrowing, but the round's held-finding rule resolves a held finding only by an added entry's title.
The decision record lists no added entry, so the finding stays open as a decision for the parent.
The rubric says a finding a ruling settles is not raised again, so the two rules conflict here.
I follow the held-finding rule because it is the more specific one, and I flag the conflict here.

## Rejected

- The writer and reader of a link hold `d.frames`' read lock across the host's `Outbound`, `Deliver` and `Settle` calls, each up to the Go client's 30-second call timeout.
  A pending install's write lock then waits behind them, and so does every other link.
  This only delays an install and ends no link, since the connection's own heartbeats keep the peer's silence bound from tripping.
  Round 1 accepted the same exposure for the reader.
  It is below BLOCKING, and this incremental round raises no new finding under that bar.
- A slow host no longer ends a link by rate: `creditBlocked` credits the offers, links and mail rates for the call's length.
  A failed mail send closes the link exactly as a failed offer send does, and does nothing worse to offers or release pushes.
- The meeting record cannot choose a wrong carrier: `link()` keeps `Mail` from the held link, and `dropLink` rewrites the meeting with `Mail` unset.
  A stale record delays a message by the handover alone.
- `PeerMail.Deliver` calls `records.Live()` and discards the result, though `records.Lookup` reads `Live` itself.
  The call is redundant but harmless, and below the incremental round's bar.
- Two lines of `_lym/landing/summary.md` no longer match the branch, and both are below the incremental round's bar.
  The line saying the stand-in's take and settle "is held by review alone, as `PATTERN-test-stand-ins` now says" is false since the F2 fix, which extended the contract test and deleted that sentence.
  The line saying "None of the new or changed tests has been run yet" conflicts with the rubric's `## Changed tests left unrun`, which reads `none`.
  The fixer may want to correct both while editing the description for the findings above.
- The contract test's Outbound comparison holds the carrier's own letters in the stand-in, so that equality check is circular.
  The other-machine filter row and the two settle rows still hold the stand-in to the carrier, so the pattern sentences claim no more than the test covers.
