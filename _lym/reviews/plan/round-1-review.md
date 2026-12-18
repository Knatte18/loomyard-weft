---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: "_lym/plan/05-approve-from-pending.md#takePending"
    summary: "An approval takes the pending offer by machine and PendingKey alone. Card 4 replaces a pending offer of the same machine and key in place, so a newer offer that arrives between the question and the yes passes. It may carry other hubs, packages, SSH destination or release key, and Approve records them and pins a release key the operator was never shown. In WSL any connection the proxy admits can send it, since the public key travels in every offer."
    fix: "In card 5, give `Approval` a field naming the whole shown offer, such as `PendingDigest` (SHA-256 of the offer's JSON as `RecordPending` stored it), in place of or beside `PendingKey`. `takePending` refuses unless the pending offer of that machine hashes to it, naming the verb again, which shows the newer offer. In card 11, `approvePending` passes the digest of the offer it showed. Turn card 5's `PendingKey` test row into: a pending offer replaced by one of the same machine and key but another release key, or another hub, is refused, with the record, the store and the pin unchanged. Fix the sentence in card 5 that says a replacement under another key is what the check catches: such an offer is a second pending entry, and `ErrTwoPendingOffers` handles it."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: "_lym/plan/08-offer-exchange.md#needsApproval"
    summary: "A package that a hub adds after approval never reaches the record or the root step. `needsApproval` is false while the key and every origin are already accepted. Card 11 routes `lym peer approve <hub machine>` with no pending offer to the hubs-and-slots change, which keeps the old packages (card 5). So the way forward that card 6's lines name records nothing, contrary to the F15 decision accepting D9."
    fix: "In card 8, make `needsApproval` also true when an offered hub that the record accepts names a package missing from that `AcceptedHub.Packages`, and say so in the Intent. Card 11's routing then sends the approval to `approvePending`, which shows and records the package. Add a row to card 8's `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`: after the other's hub facts add a package to an accepted hub, the next exchange records a pending offer. Keep card 6's wording, which then holds."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: "_lym/plan/10-release-link.md#Discovery.link"
    summary: "A held link never exchanges again. The offers are traded once, at dial, and the dialler does not dial a peer again while its link holds. HeldRelease is asked once when the link opens. So between linked peers a hub added later never becomes a pending offer, which breaks D13's 'a hub added later asks for its own approval' and D3's reader at each exchange. A release deployed after the link opened is never pushed, which breaks D16. Card 8's test row (a hub gained after approval is recorded at the next exchange) and card 9's Kick, which dials approved peers, contradict card 10."
    fix: "In card 10, have each side, on an open link at each recheck and on each Kick, send a fresh `FramePeerOffer` built by `ownOffer` (the hub facts read then) and a fresh `PeerLink`. The other side then runs `needsApproval` and `RecordPending` as at the first exchange. Each side also asks `HeldRelease` again and pushes any verified release whose serial is above the peer's latest `ReleaseRunning` and `ReleaseRefused`. Replace 'one push per link is taken' with 'one push at a time'. State in card 9 that Kick reaches open links this way, not by dialling. Add to card 10's tier1 `TestAPeerServiceInstallsOnlyAVerifiedNewerProbedReleaseAndPushesTheOneItHolds` a row: a release stored in the sender's release directory after the link opened is pushed and installed by the next recheck."
  - id: F4
    severity: BLOCKING
    class: scope
    origin: handler
    location: "_lym/plan/02-offer-public-data.md#runOffer"
    summary: "`lym peer offer` puts no hubs in its token. Card 2 adds `OfferRequest.Hubs`, but `runOffer` only changes the WSL destination and the login user. An approval with `--offer` therefore records no packages ('an origin the offer does not list records none', card 5), and the root step never installs a hub's packages on the token path. That path is D17's, and the only one for WSL-to-WSL pairs and tagged nodes. The lacking-package line's way forward cannot work there either."
    fix: "In card 2, have `runOffer` fill `OfferRequest.Hubs` from `d.liveHubs`: each live hub with the farm on whose `gate.farm.peers` names the peer, with its `gate.farm.packages`, filtered as `ownOffer` filters hub facts in card 8. Add `internal/peercli#liveHubs` under Uses. Add a `TestPeerVerbs` row: the offer token of a harness whose live hub names the peer and the packages `git` and `libssl-dev` reads back through `ReadOffer` with that hub, and `approve --offer` with that token records the packages. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: "_lym/plan/02-offer-public-data.md#OfferLogin"
    summary: "`peercli`'s `offerDestination` calls `SSHDAnswers`, a real loopback dial, with no seam. So the tier0 `TestPeerVerbs` row of the dependency's card 11 ('an own-user machine's offer names the operator's user') passes only where an sshd answers on the recorded port. It answers on this machine's port 22 and not on a machine without sshd. Card 2 does not list that row."
    fix: "In card 2, give `internal/peercli#deps` a field `sshdAnswers func(port string) bool`. `productionDeps` wires it to `peerengine.SSHDAnswers`, and `newHarness` sets it true; add the three to the Edit list. Name the own-user row in `TestPeerVerbs` and add a row with `sshdAnswers` false whose offer names no destination. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: "_lym/plan/11-approve-by-pairing-code.md#runApprove"
    summary: "After an approval with a `--hubs` subset, each later exchange names hubs the record does not accept, so a pending offer is recorded again every minute. Every later `lym peer approve <peer> --slots n` then needs a terminal and a yes, contrary to card 11's claim. The operator has no way to decline a hub for good."
    fix: "In card 5, give `Peer` a field `Declined []string` (`json:\"declined,omitempty\"`). It holds the offered origins that an approval from a pending offer left out by `--hubs`. In card 8, `needsApproval` treats a declined origin as answered unless its packages changed. In card 11, `approvePending` passes the left-out origins. Add a card 5 row: an approval with `--hubs` naming one of two offered hubs records the other as declined, and a following exchange of the same offer records no pending offer."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: "_lym/plan/08-offer-exchange.md#Discovery.exchange"
    summary: "Nothing binds the hello's name to the offer's `Machine`. The key is made and marked for the hello name, while `RecordPending` stores the offer under whatever name it carries, possibly this machine's own. Each name also leaves `ensurePeerKey`'s `<key>.lock` file, which `dropMarkedPastCap` does not remove (card 4 removes only the private and public files). So a peer that sends hellos under many names, as any proxied connection can in WSL, grows the credential directory without bound."
    fix: "In card 8, have `exchange` end the connection, recording nothing, when the read offer's `Machine` differs from the hello name or names this machine. In card 4, have `dropMarkedPastCap` also remove the key's lock file (`KeyPath(peer)` plus the lock suffix), taking that lock first. Add a row to card 4's test: a dropped key leaves no file named for that peer in the credential directory."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: "_lym/plan/10-release-link.md#Discovery.link"
    summary: "The both-approve check runs only when the link opens. A revoke, or a re-approval under another key, leaves an open link that 'stays open until either side ends'. D12 says a link stays open only between approved peers."
    fix: "In card 10, have each side re-check at each recheck and on each Kick (card 9 kicks on every record change) that its record still approves the link's peer under the link's public key. It ends the link when not, and records the meeting as closed. Add a row to `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`: after one side's `Revoke`, the next fired recheck closes the link on both sides."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/10-release-link.md#Discovery.link"
    summary: "Off WSL both services dial each other at every recheck, and card 10 only keeps the dialler from dialling again while its own link holds. A link the service answered does not stop it from dialling, so one pair can hold two links, each with its own push. That leaves open how many links a pair holds, contrary to the single push per link and the wait before `ErrInstalled`."
    fix: "In card 10, state that a service holds at most one link per peer name, whichever side dialled. It dials no peer it holds a link with. When a second connection reaches the link step while one is held, the side whose machine name sorts first keeps the older link and ends the newer one. Add a row to `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`: after both sides fire a recheck while linked, each meeting record shows one link."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/10-release-link.md#peerServiceTestFlags"
    summary: "The test flags' bound says they change only the addresses the service meets on. But the tier1 test runs the production `runPeerServiceMode`, which still sets `FarmUser` from the real `peerengine.HasFarmUser`, the policy path from the absolute `netdirs.FarmPolicyDir`, and `WSL` from the real `InWSL`. On a machine with the `lymfarm` user, the test's service syncs its test record into the real policy file, and in a WSL distribution it dials no one."
    fix: "In card 10, have the test flags also set `FarmUser` false, `WSL` false and an empty `PolicyFile` on the service's `Dirs`, and widen the bound's sentence to name what they skip: the tailscale read, the user and tag checks, farm-user mode, WSL detection and the policy write. Install, verification and the probe stay. The test's assertions do not change."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/plan/11-approve-by-pairing-code.md#approvePending"
    summary: "`runApprove` follows `Approve` with `peerengine.SyncLinkLine` and the farm-user note (`internal/peercli/verbs.go:197-212`). `approvePending` calls `Approve` and 'reports as today', but names neither step. An own-user peer approved from its pending offer could then lack its relay key line."
    fix: "In card 11, state that `approvePending`, after `Approve`, calls `peerengine.SyncLinkLine(dirs, peer)` with the same `linkLineRefusal` handling and adds `farmUserNote` on a farm-user machine, as `runApprove` does. Its envelope then carries the pool fields too. Add an assertion to the pending-approve `TestPeerVerbs` row: an own-user offer approved from the store leaves the relay key line in the harness's authorized keys file."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: "_lym/plan/05-approve-from-pending.md#approvedPackages"
    summary: "Package names are checked only in `BuildOffer` and `ReadOffer`. `takePending` reads offers back from `pending.json`, and `approvedPackages` reads names from the record into `WriteRootSteps`, both unchecked. The dependency's peer setup script expands the names unquoted into `apt-get install` as root (peer-start-root-steps `lymnet/peerengine/setup.go:339-342`), so a store or record written by another route reaches root unchecked."
    fix: "In card 5, have `checkOffer` call `checkPackages` (card 2), so a pending offer is checked as a token is. Have `approvedPackages` refuse, naming the peer and hub and the way forward `lym peer approve <peer>` with a fresh offer, any name `packageNamePattern` rejects; `Start` returns that refusal. Add a card 5 row: a record whose approved hub names `git;reboot`, decoded from literal JSON, makes `Start` refuse and write no script."
  - id: F13
    severity: LOW
    class: scope
    origin: lens:affected-set
    location: "_lym/plan/09-peer-service-discovers.md#runPeerServiceMode"
    summary: "Card 9 makes a nil `Host.HubFacts` fail loud in the peer-service mode. `farmserve`'s `testHost` (`lymnet/farmserve/starthost_test.go:31`), which runs farm modes through `RunMode` in tests, builds `Host` with no `HubFacts`, and no card sets it."
    fix: "In card 9, add `lymnet/farmserve_test#testHost` to the Edit list, setting `HubFacts` to `netkit.StandInHubFacts{Set: \"none\"}`. Unverified whether any current test starts the peer-service mode through `testHost`. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F14
    severity: LOW
    class: scope
    origin: lens:affected-set
    location: "_lym/plan/02-offer-public-data.md#MakeOffer"
    summary: "Once cards 2 and 5 remove trust as a prerequisite of offering and approving, `internal/peercli#unlinkedWayForward` (`list.go:28-30`) and `internal/gatecli#peerCause` (`farmpeer.go:119-123`) still name `lym machine release trust` as a step that makes a peer, and `TestPeerVerbs` (`cli_test.go:333`) asserts that text. No card lists them."
    fix: "In card 2, add `internal/peercli#unlinkedWayForward` and `internal/gatecli#peerCause` to the Edit list. Their way forward then names discovery and `lym peer approve <machine>`, or the token flow, without trust as a precondition. Card 2's `TestPeerVerbs` target takes the list row's new text. Unverified which gatecli test, if any, asserts `peerCause`'s text. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F15
    severity: LOW
    class: scope
    origin: lens:affected-set
    location: "_lym/plan/06-package-lines-name-peer-start.md"
    summary: "Card 6 finds its lines only by the literal `apt-get install`. `internal/gatecli/farmdoc.go` describes the pair line's package wording without that literal (lines 31 and 80), so the search misses it, though it describes a line the card rewords."
    fix: "In card 6, add `internal/gatecli/farmdoc.go` to the Edit list, with its passages on the lacking-package line naming `lym peer start`. Widen the card's search to `grep -rn \"lacking\\|packages\" internal/gatecli/farmdoc.go` beside the `apt-get install` one. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: "_lym/plan/08-offer-exchange.md"
    summary: "Cards 1 and 8 each create package tests of two tiers without naming the test files: card 1 a tier0 and a tier3 test in `lymnet/tailnet`, card 8 a tier0 and a tier1 test in `lymnet/peerservice`. PATTERN-test-speed's background (`pattern/PATTERN-test-speed.md:28`) has one file name one tier, which a scan enforces. The new tier1 tests of card 7 (`cmd/lym`) and card 10 (`internal/farmlive`) name no file either."
    fix: "Name a test file per tier in each card's Intent: card 1 `lymnet/tailnet/status_test.go` (tier0) and `lymnet/tailnet/contract_test.go` (tier3); card 8 `lymnet/peerservice/discovery_test.go` (tier0) and `lymnet/peerservice/meeting_integration_test.go` (tier1); card 7 a `cmd/lym` file holding only `TestHubFacts_TheStandInAnswersAsTheReaderDoes`; card 10 an `internal/farmlive` file following that package's `*_integration_linux_test.go` form."
---

### [BLOCKING] An approval can record and pin an offer the operator was never shown

**Location:** `_lym/plan/05-approve-from-pending.md#takePending`, with card 11's `approvePending` and card 4's `RecordPending`.

**Issue:** Card 4 replaces an offer of the same machine and public key in place (04-pending-store.md:46). Card 5 binds the yes only to `PendingKey` (05-approve-from-pending.md:42-44), and card 11 passes the shown offer's key (11-approve-by-pairing-code.md:46).
A newer offer under the same key, arriving between the question and the yes, therefore passes.
`Approve` then records its hubs, packages and SSH destination, and on a machine that trusts no key it pins its release key (card 5, line 53).
The pairing code covers the release key, but it was computed over the offer that was replaced.
A public key is public data, carried in every offer.
In WSL, where every proxied connection is answered (D12's bound), any tailnet member the proxy admits can send such an offer.
Pinning a release key from it hands that sender the operator's releases.
The refusal card 5 describes, a newer offer under another key, never happens: such an offer is a second entry, which `ErrTwoPendingOffers` covers.

### [BLOCKING] A package a hub adds after approval never reaches the record

**Location:** `_lym/plan/08-offer-exchange.md#needsApproval`, with cards 5, 6 and 11.

**Issue:** `needsApproval` is false while the record approves the key and accepts every offered origin (08-offer-exchange.md:79), so a package added to an accepted hub makes no pending offer.
Card 11 sends `lym peer approve <hub machine>` with no pending offer to the hubs-and-slots change (11-approve-by-pairing-code.md:36), and card 5 keeps a kept hub's packages there (05-approve-from-pending.md:60).
So card 6's way forward, the new approval that records the package (06-package-lines-name-peer-start.md:22), records nothing.
The F15 decision accepting D9 says a root step runs again for a package a hub adds after approval; the plan provides no path for that.

### [BLOCKING] A held link never exchanges again, so later hubs and releases never travel

**Location:** `_lym/plan/10-release-link.md#Discovery.link`, with cards 8 and 9.

**Issue:** Offers are traded once, before `link` (10-release-link.md:62).
The dialler does not dial a peer again while its link holds (line 65).
`HeldRelease` is asked once, when the link opens (line 66), and the receiver takes one push per link (line 69).
Between approved peers the link stays open, so the following never happens until a restart:

- a hub the other machine adds never becomes a pending offer, against D13's "A hub added later asks for its own approval" and D3's reader at each exchange;
- a release the operator deploys after the link opened is never pushed, against D16's "it pushes a newer verified release it holds".

Card 8's test row has a gained hub recorded at the next exchange after approval (08-offer-exchange.md:98).
Card 9's `Kick` dials the approved peers at once (09-peer-service-discovers.md:35).
Both contradict card 10's no-redial rule.

### [BLOCKING] Token-flow offers carry no hubs, so their approvals record no packages

**Location:** `_lym/plan/02-offer-public-data.md#runOffer`.

**Issue:** Card 2 gives `OfferRequest` its `Hubs` (02-offer-public-data.md:38), but `runOffer` changes only the WSL destination and the login user (lines 56-57).
`ownOffer` in card 8 fills hubs from the hub facts, and nothing on the `lym peer offer` path does.
With `--offer`, card 5 records packages only for origins the offer lists (05-approve-from-pending.md:60), so the token path records none.
The peer setup script then never installs a hub's packages for a pair that uses D17's token flow, which is the only flow for two WSL distributions and tagged nodes.
`peercli` already reads live hubs with their gate config through `deps.liveHubs` (`internal/peercli/cli.go:68-69`).

### [MEDIUM] The own-user offer row turns on a real sshd

**Location:** `_lym/plan/02-offer-public-data.md#OfferLogin`.

**Issue:** `offerDestination` calls `SSHDAnswers`, a TCP dial to loopback (02-offer-public-data.md:49-50), with no `deps` seam.
The dependency's tier0 `TestPeerVerbs` row asserts that an own-user offer names the operator's user (ahead plan, 11-offer-destination.md).
That row passes only where an sshd listens on the recorded port: it does here (port 22) and fails on a machine without one.

### [MEDIUM] A `--hubs` subset leaves a pending offer that comes back every minute

**Location:** `_lym/plan/11-approve-by-pairing-code.md#runApprove`.

**Issue:** After an approval naming fewer hubs than offered, the next exchange names unaccepted origins, so `needsApproval` records a pending offer again (08-offer-exchange.md:79).
Card 11 routes any approval of a peer with a pending offer to `approvePending` (line 36), so a later `--slots` change needs a terminal and a yes.
That contradicts card 11's claim (line 37).
Nothing records that the operator declined a hub.

### [MEDIUM] The hello name is not bound to the offer, and key lock files outlive their keys

**Location:** `_lym/plan/08-offer-exchange.md#Discovery.exchange`, with card 4's `dropMarkedPastCap`.

**Issue:** The key is made and marked for the hello name (08-offer-exchange.md:73-75), but the offer recorded is whatever `ReadOffer` returns (line 78).
Its `Machine` may differ from the hello name, or name this machine.
`ensurePeerKey` creates `<key>.lock` beside each key (`lymnet/peerengine/offer.go:173`), and card 4's `dropMarkedPastCap` removes only the private and public files (04-pending-store.md:54).
A flood of hello names, which WSL answers from any proxied address, leaves one lock file per name.

### [MEDIUM] An open link survives a revoke or a key change

**Location:** `_lym/plan/10-release-link.md#Discovery.link`.

**Issue:** The approval check runs when the link opens, and the link then stays open until either side ends (10-release-link.md:62-65).
D12 says "A link stays open only between approved peers" (decision-record.md:110).
No card closes a link when the record stops approving its peer or its key.

### [MEDIUM] One pair can hold two links

**Location:** `_lym/plan/10-release-link.md#Discovery.link`.

**Issue:** Off WSL each service dials each same-user online peer at every recheck (08-offer-exchange.md:68).
Card 10 stops only the dialler from dialling again while its own link holds (10-release-link.md:65).
A link the service answered does not stop it from dialling, so the two services can each hold one link per direction.
That gives two pushes of one release and two links that both wait before `ErrInstalled` (line 70).

### [MEDIUM] The test flags' bound leaves real farm-user, policy and WSL reads in place

**Location:** `_lym/plan/10-release-link.md#peerServiceTestFlags`.

**Issue:** The tier1 test runs `lym farm peer-service` through the production `runPeerServiceMode` (10-release-link.md:74, 81).
That mode sets `FarmUser` from `peerengine.HasFarmUser` (09-peer-service-discovers.md:37), an `os/user` lookup of `lymfarm`, and `WSL` from `InWSL`.
`Dirs.PolicyFile` is the absolute `/var/lib/lymfarm-policy/policy.json` (`lymnet/peerengine/dirs.go:38`, `lymnet/netdirs/netdirs.go:108`).
On a machine with the farm user, the dependency's `SyncPolicy` in the same mode writes the test's record into the real policy file.
In a WSL distribution the service listens on the distribution's address and dials no one.
The card's bound says the flags change only the addresses (line 75), which misses these.

### [MEDIUM] Approving from a pending offer skips the relay key line and the farm-user note

**Location:** `_lym/plan/11-approve-by-pairing-code.md#approvePending`.

**Issue:** `runApprove` calls `peerengine.SyncLinkLine` after `Approve` and adds `farmUserNote` on a farm-user machine (`internal/peercli/verbs.go:197-212`).
`approvePending` calls `Approve` and "reports as today" (11-approve-by-pairing-code.md:46), but names neither step.
An own-user peer approved from discovery could then lack the relay key line that `SyncLinkLine` writes (`lymnet/peerengine/linkline.go:39-44`).

### [MEDIUM] Package names reach the root script unchecked from the store and the record

**Location:** `_lym/plan/05-approve-from-pending.md#approvedPackages`.

**Issue:** Card 2 checks package names in `BuildOffer` and `ReadOffer` only.
Card 5's `Approve` runs `checkOffer`, which does not run `checkPackages`, on offers read back from `pending.json`.
`approvedPackages` hands the record's names to `WriteRootSteps` unchecked (05-approve-from-pending.md:62-63).
The dependency's peer setup script expands them unquoted into a root `apt-get install`.

### [LOW] `testHost` builds a Host without hub facts

**Location:** `_lym/plan/09-peer-service-discovers.md#runPeerServiceMode`.

**Issue:** Card 9 makes a nil `Host.HubFacts` fail loud for the peer-service mode (09-peer-service-discovers.md:31).
`lymnet/farmserve/starthost_test.go:31`'s `testHost`, the host farm modes run on in tests, sets none, and no card lists it.

### [LOW] Two way-forwards still make trust a pairing prerequisite

**Location:** `_lym/plan/02-offer-public-data.md#MakeOffer`.

**Issue:** `internal/peercli/list.go:28-30` and `internal/gatecli/farmpeer.go:119-123` name `lym machine release trust` as a step toward a peer.
`internal/peercli/cli_test.go:333` asserts that text.
After cards 2 and 5 an offer and an approval need no trust, and no card lists these.

### [LOW] Card 6's search misses farmdoc.go

**Location:** `_lym/plan/06-package-lines-name-peer-start.md`.

**Issue:** `internal/gatecli/farmdoc.go:31,80` describe the lacking-package pair line without the literal `apt-get install` that card 6 searches for.
They describe a line card 6 rewords.

### [LOW] Two-tier test packages name no test files

**Location:** `_lym/plan/08-offer-exchange.md`, with cards 1, 7 and 10.

**Issue:** `pattern/PATTERN-test-speed.md:28` holds one test file to one tier, and a scan enforces it.
Cards 1 and 8 each create tests of two tiers in one new package and name no file for either, and cards 7 and 10 name no file for their tier1 tests.

## Rejected

- affected-set's shell guard row (`internal/shellguard/rows_integration_test.go:353`): the `peer-grant` row matches `approve` whatever its flags (the dependency's card 10 bound and `internal/shellguard/doc.go:109`). A row for the form without `--offer` would test no new behaviour, so the test-economy rule does not admit it.

Focus entries settled with no finding:

- The tier0 budget, focus 9: `records.WriteFile` and `UpdateJSON` write through a rename with no fsync (`lymnet/internal/records/records.go:72-120`), and `ensurePeerKey` generates ed25519 keys, so 257 keys fit card 4's 0.3 s.
- Card 6's search, focus 10: over every file type outside `_lym`, the search finds `apt-get install` only in `machinesetup`, `machinecli` and the Windows script the dependency removes. The one hit outside card 6's scope is F15.
- Card 13's PATTERN figures, focus 11: `PATTERN.md` is 15,522 bytes; the four lines shrink by 92, 96, 125 and 55 bytes (368); the new line with its newline is 355 bytes. Each dropped clause has its background named. `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` and `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` exist in the dependency's worktree.
- The module's layer rules, focus 6: `peerservice` and `tailnet` are network-layer packages. `peerservice` imports `farmlisten`, `farmwire`, `lymrelease` and `peerengine`, all in `networkLayerPackages` (`cmd/lym/networkmodule_test.go:94`). `farmserve` importing them goes farm layer to network layer.

## Focus departures

- "Cards 9 and 10 against D12's bind, admit and re-read rules: read `lymnet/farmserve`'s peer service mode in the code." The mode does not exist in this tree or in the dependency's worktree yet: peer-start-root-steps has landed cards 1 to 4, and its card 7 builds the mode. I judged the lock, loop, wake and error handling against that card in `_lym/loom/ahead/peer-start-root-steps/plan/07-peer-service-mode.md`.
- "Card 10's tier1 test and its `-test-listen` and `-test-peer` flags: read the peer service mode and `lymbin` in the code." For the same reason, I read `lymbin` in the code and the peer service mode in the dependency's card 7; F10 records what that showed.
