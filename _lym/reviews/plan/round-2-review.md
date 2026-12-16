---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Card 2 step 5 now lists AllowStreamLocalForwarding no in the drop-in, says why, and the tier1 setup test names it among the drop-in's lines. Read: handoff.go listens on handoff.sock in the install directory (listenHandoff, mode 0600), and sshd_config(5) on this machine gives the default yes for AllowStreamLocalForwarding."
  - id: F2
    status: resolved
    answer: "The listed added entry \"Added after Discussion (parent, 2026-12-16): F2: PATTERN-test-isolation stays\" settles it. Card 4 no longer edits pattern/PATTERN-test-isolation.md, and its TestFarmPair step starts no farm server; card 1's start subtest runs under lymbin.StartFarm, which the entry allows."
  - id: F3
    status: resolved
    answer: "Card 2 step 3 does every step inside the install directory as the farm user through one runuser -u call, root only opens the operator's lym and pipes it in, step 1 refuses without runuser, and the Intent states the bound. The policy directory is /var/lib/lymfarm-policy, apart from the install directory, so step 2's root writes follow no farm-user path."
  - id: F4
    status: resolved
    answer: "Card 2 has Approve put a narrowed peer's dropped ports into Revoked through withRevokedPorts with the approval's revision, extends the RevokedPeer comment, and adds the step to TestPolicyFileFollowsEveryChange's first row."
  - id: F5
    status: resolved
    answer: "Card 3's entryFailure judges exit 2 ahead of the lym farm: line and names both ways past it; card 2 states the opposite case beside its older-operator sentence. cmd/lym/farm.go has farmExitUsage = 2 and farmExitUnknown prints the lym farm: line with exit 2, as the card says."
  - id: F6
    status: resolved
    answer: "Card 7 drains for given-up forwards only while the listener holds no farm, every kept forward is given up and no link redials or awaits its first dial, and drops the words as today. Read: drainingWithForward in internal/farmlisten/forward.go today drains whatever the listener holds."
  - id: F7
    status: resolved
    answer: "Card 7's greet sends the loopback candidate only while the link's recorded port is above 0, and Options.Candidates otherwise, with the input named."
  - id: F8
    status: resolved
    answer: "Card 11's linkLine puts the approving PATH ahead of the command and TestPeerVerbs expects the exact line; card 10 says the listener reads its toolchain on that PATH."
  - id: F9
    status: resolved
    answer: "The listed added entry \"Added after Discussion (parent, 2026-12-16): F9: an own-user runner serves no sender that also has a farm user\" settles it; the overview's shared decision and card 12 say the same."
  - id: F10
    status: resolved
    answer: "Card 8 lists internal/gatecli#FarmBarLine and internal/gatecli#execution.farmThrottle under Edit and states each rule and the two accepted gaps. Both symbols exist in internal/gatecli/farmthrottle.go."
  - id: F11
    status: resolved
    answer: "Card 8 lists internal/peercli#unlinkedHubPeers under Edit with the own-user rule; the function exists in internal/peercli/list.go. internal/peercli/doc.go stays off card 8."
  - id: F12
    status: resolved
    answer: "Card 8 lists internal/gatecli/doc.go, farmcore JoinFacts and JoinDue and docs/overview.md under Edit, and none of cards 1 and 3 to 7 lists internal/gatecli/doc.go under Uses."
  - id: F13
    status: resolved
    answer: "Card 10 lists pattern/PATTERN-cli-cobra.md under Edit and says its peercli bullet gains selfexec, gatecli, hubregistry and hubgeom. The background's peercli bullet lists the current packages, as the card says."
  - id: F14
    status: resolved
    answer: "Card 12 extends pattern/PATTERN-daemon-wakeups.md with the link.go bullet, and card 7 edits the same file for the forward's bullet."
  - id: F15
    status: resolved
    answer: "Card 4 says each run of the peer setup script installs the operator's own lym over a signed release too, and limits the bullet to a farm machine whose script has not run."
  - id: F16
    status: resolved
    answer: "Card 4 lists internal/gateslot/template.yaml and internal/gateslot#FarmConfig under Edit, internal/gateslot/doc.go under Uses, and names the second search. FarmConfig exists in internal/gateslot/config.go."
  - id: F17
    status: resolved
    answer: "Card 4 keeps lym gate farm start in the refusal of a farm that names no peer and lists TestListenerLeaserFarm_AFarmOfAnotherPeerThanTheChosenOneIsRefused under Uses; the test exists in internal/gatecli/farm_test.go."
  - id: F18
    status: resolved
    answer: "Card 7 says awaitFarmForward compares its link's own Forward record and no longer calls State.ForwardDestination. The callers I found are awaitFarmForward in farmssh.go and startFarmListenerUnderStartLock, decideListenerReplace, runFarmListen and listenerDrainCause, which cards 7 and 8 edit."
  - id: F19
    status: resolved
    answer: "Card 2 has MakeOffer store only a destination that logs in as lymdirs.FarmUserName, told by farmcore.ParseDestination, whose Endpoint carries User. The overview's decision and card 12's bullet hold the offer to the farm user's destination only while the record's mode is not own-user."
  - id: F20
    status: resolved
    answer: "Card 8 lists internal/farmlisten#State.DownReason under Edit, keeps the opening TestDownReason asserts, and card 6 no longer lists it under Uses."
  - id: F21
    status: resolved
    answer: "Card 12's open reads OwnUser.Senders anew before it asks hubs, ends the loop when the sender is gone and uses the destination read then."
  - id: F22
    status: resolved
    answer: "Card 11 says the lock's path derives from Dirs.RecordPath with a suffix constant in internal/peerengine and extends pattern/PATTERN-lym-files.md."
  - id: F23
    status: resolved
    answer: "Card 1's start subtest reads the detached server's command line from /proc by the pid in the pid file and checks the serve mode and no token; card 4's list says where the check went."
  - id: F24
    status: resolved
    answer: "Card 1's Edit no longer lists cmd/lym#TestFarmModeArgs."
---

No finding is raised this round.
Each prior finding's fix reads in the plan, and the facts they rest on hold in the code I read:
`handoff.go`'s socket, `sshd_config(5)`'s `AllowStreamLocalForwarding` default, `farmExitUsage`, the callers of `State.ForwardDestination`, `ParseDestination`'s `User` field and the `PATTERN-test-isolation` text.
The focus's five questions each have a verdict:

- Card 2's drop-in closes unix-socket forwards with `AllowStreamLocalForwarding no`; TCP forwards stay bound by `permitlisten` and `AllowTcpForwarding remote`.
- Card 2's root steps inside the install directory run as the farm user, and the Intent states the bound.
- Card 4's `TestFarmPair` step starts no farm server, so `PATTERN-test-isolation` holds as written and no PATTERN change is owed.
- Cards 7 and 8 name each reader of the farm machine record and the texts they falsify.
- Cards 7, 10, 11 and 12 edit every PATTERN background whose rule their change makes stale, and state what each new wait, lock and listener start lets through.

## Rejected

- Card 7's sentence that a listener with a peer that dials in by itself never drains for a forward is wider than the three conditions before it:
  after the first-dial grace, a listener whose dial-in peer has not connected and whose only forward is given up meets all three and drains.
  An incremental round raises new findings only at BLOCKING, and this wording changes no data and lands no wrong code, so it is not raised.
