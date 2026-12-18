---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: pattern/PATTERN-network-module.md:9
    summary: "The PATTERN-network-module rule, in PATTERN.md and its background, says lym reaches lymnet through its API and its two interfaces, but the diff adds a third crossing interface, peerservice.MachineMail, and no declared PATTERN change rewords the rule."
    fix: "This needs a PATTERN change only the run's parent can declare. Option one: the parent declares the change, and the fixer rewords both the Rule line in pattern/PATTERN-network-module.md and the PATTERN-network-module line in PATTERN.md from \"its two interfaces\" / \"two interfaces\" to \"its interfaces\", or names the three: farmjob.Jobs, peerservice.HubFacts and peerservice.MachineMail. Option two: the parent rules the third interface out, and the mail seam is redesigned so that no new interface crosses into the module."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: cmd/lym/machinemail_integration_test.go#TestMachineMail_TheStandInAnswersAsTheCarrierDoes
    summary: "netkit.StandInMachineMail's Outbound and Settle stand in for creel's take and settle in TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending, but no contract test holds them to creelcli.PeerMail. PATTERN-test-stand-ins admits only contract-tested lymnet stand-ins, and the diff's new background sentence that exempts them (\"held by review alone\") is an undeclared weakening of that rule."
    fix: "Extend TestMachineMail_TheStandInAnswersAsTheCarrierDoes so that it posts a machine message from the hub's orch to beta::<shortname>:orch on the in-process daemon. Then compare creelcli.PeerMail.Outbound(\"beta\") with the stand-in's Outbound after Hold of the same letter, call Settle on both with an empty refusal and with a refusal, and assert that each then stops answering the letter from Outbound. Finally, delete the sentence \"Its take and settle of outbound letters is held by review alone.\" from pattern/PATTERN-test-stand-ins.md, and drop \"for which letters it takes and refuses\" there and in pattern/PATTERN-network-module.md. Unverified: whether a cmd/lym test can post machine mail as an orch strand to the in-process daemon (on Linux a strand claim is accepted only from the strand's pane; I read no creelfake seam for it). If no such seam exists, this becomes a decision for the parent: build the seam, or declare the exception as a PATTERN change."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/peermail.go:341
    summary: "Deliver answers a failed records lookup (no hub holds the shortname, or a hub momentarily drops out of Live) as a refusal for good. The sender then returns the message as peer-refused and the relay never carries it, though the relay's inbound path routes by channel and needs no lookup. The return notice wrongly says that machine's creel refuses the same message on every route."
    fix: "In PeerMail.Deliver (internal/creelcli/peermail.go), answer a records.Lookup error that matches hubregistry.ErrUnresolved but not hubregistry.ErrSharedShortname as no answer, returning \"\" and the error, so the link offers the letter again and the relay takes over after its handover. Keep a shared shortname as a refusal. Make the matching change in the contract row ToAnOrchOfAShortnameNoHubHolds in cmd/lym/machinemail_integration_test.go: the carrier's Deliver now answers an error, so the row expects an error from both sides. Make netkit.StandInMachineMail.Deliver answer an error, not a refusal, for a To whose shortname no entry of Orchs shares. Then reword the peer-refused branch of machineHoldWayForward (internal/creelengine/machinemail.go:255) so that it only tells the sender to act on the refusal the reason quotes, and drops \"since that machine's creel refuses the same message whichever route carries it\"."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/mail.go#takeLetter
    summary: "takeLetter and takeAnswer call the host's Deliver and Settle on the link's reader, and each call can take up to 30s against a daemon that does not answer. The wait is never credited to the offers, links and mail rates the way a release receive is, so after a stall of a few minutes the queued offer and link frames pass the burst of 2 and end the link. Meanwhile the read lock on d.frames holds up Run's install path and, behind its pending lock, every other link."
    fix: "In takeLetter and takeAnswer (lymnet/peerservice/mail.go), take began := time.Now() before the d.Mail.Deliver or d.Mail.Settle call, and after it credit open.offers, open.links and open.mail with time.Since(began). This mirrors the FrameReleasePush case in takeFrame (lymnet/peerservice/link.go:258-264), so a slow host no longer ends the link by rate. Note in the comments of both functions that a slow host delays the link's reader by the length of its call. The lock exposure to Run's install path stays; it matches the release receive, which also holds the read lock for its whole length."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/peermail.go:318
    summary: "Settle returns nil for every daemon refusal, not only for a letter the daemon no longer holds. A refused settle, such as a journal write failure, is never logged. The message stays pending, the link has already forgotten the letter, and it is sent, deduped and refused again every round until its hour."
    fix: "In PeerMail.Settle (internal/creelcli/peermail.go), delete the `if creelengine.IsDaemonRefusal(err) { return nil }` branch and return err. Delete the doc line \"A daemon that no longer holds the letter has settled it already, which is no failure.\" A settle of a message another carrier already settled is a no-op that answers nil (SettleMachineDelivered and SettleMachineReturned in internal/creelengine/machinemail.go), so only a real refusal now reaches takeAnswer's warning."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/creelcli/slackbridge.go#SendReady
    summary: "The goal is to send creel mail over a peer link when one reaches the machine, but a post still needs Slack set up and the orch's slack button on (SendReady), and a delivery needs the daemon's Slack bridge. Two linked machines without Slack exchange no mail, and only the change description's own claim backs that narrowing."
    fix: "This is a choice for the run's parent. Accept the narrowing, keeping the relay ready for every message as its fallback and filing the Slack-less case as a board note. Or let a post to a machine that a mail-carrying link reaches pass SendReady without Slack readiness, and let DeliverMachine take a link's letter in a daemon without the Slack bridge."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/machinemail.go:199
    summary: "A link refusal that arrives after the two-minute handover can be settled returned while the relay's Slack post of the same message is still unsettled. The relay's settle then marks it delivered with a late notice that it did reach the other machine, so the sender is told the message was both returned and delivered, though the receiving creel refused it."
    fix: "In SettleMachineDelivered (internal/creelengine/machinemail.go), when the entry was returned with a reason that MachinePeerRefused leads, journal nothing and leave the message returned. This needs the fold to keep the return reason on machineOutboundEntry (internal/creelengine/fold.go:188), which it does not do in the fields I read up to HoldReason; whether a later field holds it is unverified. Add a row to TestStore_MachineOutbound that returns a message with a peer-refused reason, then settles it delivered as the relay, and asserts that it stays returned and gets no late notice."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/link.go:150
    summary: "When a second connection to a peer opens no link while a held link stays open, link() records the meeting with Linked true and Mail false, though the held link still carries mail. The relay then posts every message at once, beside the link."
    fix: "In the `!own.Approves || !theirs.Approves` branch of link() (lymnet/peerservice/link.go), set `meeting.Mail = held != nil && d.Mail != nil && held.latest().Mail` beside `meeting.Linked = held != nil`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmwire/doc.go:161
    summary: "The # Peer exchange section of the farmwire package doc lists an open link's frames as offers, link frames and release pushes, and says a link ends on any other frame. FramePeerMail and FramePeerMailAck now travel on an open link."
    fix: "In lymnet/farmwire/doc.go, insert before \"A link ends on any other frame.\" the sentence \"Between sides whose PeerLink says they take mail it also carries FramePeerMail letters and their FramePeerMailAck answers.\""
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/goclient.go:302
    summary: "Doc comments outside the diff still name the relay as the only carrier, or the link as carrying offers alone: the GoClient machine verbs, the MachineOutbound type and the link.go file header."
    fix: "In internal/creelcli/goclient.go, change \"Only the relay's program client may take.\" to \"Only a carrier's program client may take.\" Make the same change on the report, settle and deliver doc lines at 309, 316, 323 and 330, and on 317 change \"settles message id as posted to Slack at slackTS\" to \"settles message id as delivered, with the Slack timestamp of the relay's post, empty for the peer service\". In internal/creelengine/machinemail.go:54, change \"as a take hands it to the relay\" to \"as a take hands it to a carrier\". In lymnet/peerservice/link.go:1, change the header to \"link.go holds the link between two approved peers, which carries fresh offers and releases both ways while it is open, and the mail of a side that takes it.\""
  - id: F11
    severity: LOW
    class: design
    origin: handler
    location: _lym/landing/summary.md:66
    summary: "The Merge danger blast radius names creel alone, but the diff also changes the peer link's writer loop, which now ends a link on a failed mail send and stalls on its host. A fault there breaks the link's offers and release pushes between machines too."
    fix: "In _lym/landing/summary.md, change the line to `**Blast radius:** machines`."
---

### [BLOCKING] The network-module rule names two interfaces, and the diff adds a third

**Location:** `pattern/PATTERN-network-module.md:9`, and the `PATTERN-network-module` line in `PATTERN.md:8`.

**Issue:** The rule reads "lym reaches it through its API and its two interfaces", and the `PATTERN.md` entry reads "lym reaches it only via its API and two interfaces".
Before the diff, two interfaces crossed in: `farmjob.Jobs` and `peerservice.HubFacts`.
The diff adds `peerservice.MachineMail`, and lists it under "What crosses into the module" in the same background file.
So the code breaks a listed constraint as the constraint is worded.
This round's directive declares no PATTERN change, so the wording cannot just be edited in the diff; the parent decides.

### [BLOCKING] The machine mail stand-in's take and settle are held by no contract test

**Location:** `cmd/lym/machinemail_integration_test.go#TestMachineMail_TheStandInAnswersAsTheCarrierDoes`, together with `pattern/PATTERN-test-stand-ins.md:47`.

**Issue:** The peer service's integration test drives `StandInMachineMail.Outbound` and `Settle` as creel's carrier:
it holds letters, waits on `Settled()`, and asserts what each side settled.
The contract test compares only `Deliver`, and only whether each side takes or refuses.
`PATTERN-test-stand-ins` lets `lymnet` stand in for lym only where "a contract test of lym holds each to the real module", and its `PATTERN.md` entry says "bar `lymnet`'s contract-tested ones".
The diff adds "Its take and settle of outbound letters is held by review alone." to the background.
That loosens the rule, and no declared change backs it.

### [MEDIUM] A failed hub lookup on the receiving machine is sent back as a refusal for good

**Location:** `internal/creelcli/peermail.go:341`.

**Issue:** `records.Lookup` refuses with `ErrUnresolved` when no live hub reads the shortname.
`Live` also drops a hub whose Bolt record does not read its shortname at that moment.
`Deliver` answers either case as `err.Error(), nil`, so the peer settles the message returned with a `peer-refused:` reason.
A returned message is no longer pending, so the relay never posts it, although the relay's inbound path delivers by the channel's local orch and would reach the hub.
The way forward then claims "that machine's creel refuses the same message whichever route carries it" (`internal/creelengine/machinemail.go:255`).
That is false for this refusal, which comes from the carrier and not from creel.
A daemon refusal (`client.go:308`) stays final, as it is on the relay's inbound path (`internal/slackengine/bridgein.go:360`), so that part is consistent.

### [MEDIUM] A slow host stalls the link's reader, uncredited, until the link ends

**Location:** `lymnet/peerservice/mail.go#takeLetter`, and `takeAnswer` beside it.

**Issue:** The reader runs `takeFrame` under `d.frames.RLock` (`link.go:197-199`).
A letter calls `d.Mail.Deliver`, and an answer calls `d.Mail.Settle`.
Through `creelcli.PeerMail`, each of these is a daemon call bounded by `goCallTimeout` of 30 seconds (`internal/creelcli/goclient.go:22`).
The peer sends up to `mailPerRound` letters per round, so a daemon that accepts but does not answer stalls the reader for minutes.
The peer's writer keeps sending an offer and a link frame at each minute's wake.
When the reader resumes, `admit` refills the offers and links rates only to their burst of 2.
The third queued frame then ends the link with "the peer sends offers more often than once a second".
The `FrameReleasePush` case credits its blocked time to every rate (`link.go:262-264`); the mail cases do not.

### [MEDIUM] Settle swallows every daemon refusal

**Location:** `internal/creelcli/peermail.go:318`.

**Issue:** `IsDaemonRefusal` matches every `!OK` answer of the daemon (`internal/creelengine/client.go:308`), and `Settle` returns nil for all of them.
The doc justifies this only for a daemon that no longer holds the letter.
A settle of a message another carrier settled already is a no-op that answers nil, so that justification needs no swallow.
With the swallow, `takeAnswer`'s warning never logs a real settle failure.
`answered` has already dropped the letter from `sentMail`, so the next round sends it again.
The receiver dedupes it and answers empty, and the settle is refused again, round after round, until creel returns the message at its hour.

### [LOW] Machine mail over a link still requires Slack

**Location:** `internal/creelcli/slackbridge.go#SendReady`.

**Issue:** `postMachine` still refuses an orch the Slack bridge finds not ready: no button, a button off, or Slack unconfigured.
`DeliverMachine` still refuses in a daemon with no Slack bridge (`errNoBridge`).
The goal asks for a link to carry mail when one reaches the machine.
The narrowing to machines with Slack ready comes only from the change description's design note.
It is defensible, since the relay is every message's fallback, but it is the parent's call.

### [LOW] A message can be reported both returned and delivered

**Location:** `internal/creelengine/machinemail.go:199`.

**Issue:** Take a link answer that comes later than `peerHandover`, for instance from a receiving daemon that was down.
The relay may have posted the message to Slack and written it to `posts.Accepted` by then, without having settled it yet.
The link's `SettleMachineReturned` returns it with `peer-refused`.
The relay's `settleDelivered` then settles the returned message delivered, and posts "did reach the other machine".
The receiving machine's creel refused it, so the second notice is false.

### [LOW] A connection that opens no link writes a meeting with mail off while the held link carries mail

**Location:** `lymnet/peerservice/link.go:150`.

**Issue:** In the branch where one side does not approve, `meeting.Linked` is `held != nil` and `meeting.Mail` stays false.
`RecordMeeting` replaces the held link's meeting, so the relay reads the machine as not carried by a link and posts each message at once.
The receiver dedupes the messages, so the only cost is the second carrier.

### [LOW] The farmwire protocol doc does not list the mail frames on an open link

**Location:** `lymnet/farmwire/doc.go:161`.

**Issue:** The `# Peer exchange` section lists the frames of an open link and says "A link ends on any other frame.", while frames 28 and 29 now travel on one.

### [LOW] Doc comments outside the diff still name the relay as the only carrier

**Location:** `internal/creelcli/goclient.go:302`, and also `:309`, `:316`, `:317`, `:323`, `:330`, `internal/creelengine/machinemail.go:54` and `lymnet/peerservice/link.go:1`.

**Issue:** The machine verbs of the Go client say only the relay's program client may call them, but the `PEER` client now calls the same verbs.
`MachineOutbound` says a take hands it to the relay.
The `link.go` header names only offers as what a link carries.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:66`.

**Issue:** `writeLink` now runs `carryMailUntilWoken` between offer rounds and closes the link when a mail send fails.
The reader blocks on host calls (F4), and a link that ends takes its offers and release pushes with it.
So a mistake here reaches the peer links between machines, not only creel.
The door call `one-way` holds: the diff adds frame types and record fields another binary reads.

## Notes on the focus

- Two carriers: the receiving creel stores a message both carriers bring only once, through the existing sender-address and sending-id dedupe, and a second settle is a no-op.
  The one order that reports a message both returned and delivered is F7.
  The hour timer returns an unsettled message whichever carrier holds it, and neither carrier offers it afterwards.
- Refusal against no answer: a records read failure, a hub-geometry failure and a daemon that is down each give no answer, so the letter is offered again.
  The lookup refusal (F3) and the settle swallow (F5) are the defects found.
- Handover: the meeting's `Machine` is the peer's own machine name from its offer, which is the receiving machine part of the address creel parses.
  A stale or unreadable record delays a message by the handover at most, or not at all. F8 is the one record state that drifts.
- Link bounds: creel caps a line at 8 KiB, so a letter's JSON frame stays under `MaxFrameBytes` even with escaping.
  A well-behaved peer sends at most 8 letters and 8 answers a second, within `mailPerSecond`.
  The stall is F4.
- Version and approval: letters go only to a side whose last `PeerLink` sets `Mail`, and a link opens only when both sides approve.
  A revoked approval closes the link at the writer's next wake.
  The sender address is the authenticated link peer's name joined to the letter's `From`, the same trust the relay's envelope gives.
- Scope wording: the PATTERN text and `docs/overview.md` name both routes. F1, F2, F9 and F10 are what is left unsaid or overclaimed.
- Tests: each new behaviour has a test that fails without it. The stand-in's gap is F2.
  The farm route allowance admits `internal/creelcli/` only because `MachineMail`'s signature carries farmwire's letter types, which its `Why` names.
