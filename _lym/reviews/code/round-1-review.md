---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: lymnet/peerservice/link.go:104
    summary: "A link opens on the peer's claimed name and public key with no proof of the private key, so any host discovery answers can act as an approved peer"
    fix: "Make each side prove it holds the private key of the public key its offer names, before recordWhenNeeded records the offer and before Discovery.link opens a link. In lymnet/peerengine export a sign function over this machine's key for a peer (readOrMakeSigner and ensurePeerKey are unexported) and a verify function over an authorized-keys public key. In lymnet/farmwire give PeerHello an ephemeral X25519 public key and PeerOffer a signature over both ephemeral keys, both machine names and the offer token. In lymnet/peerservice/exchange.go verify the signature against offer.PublicKey, end the connection when it fails, and key every later frame with a secret derived from the X25519 pair (for instance by a second farmwire.Handshake with it as token), since frames keyed by the public discoveryToken can be injected by a relay. Update farmwire/doc.go, the peerservice doc, TestDecodePairing's field names and the raw-peer helpers in lymnet/peerservice/discovery_test.go, and add a row where a peer that replays another machine's public key records no pending offer and gets no link. Unverified: that farmwire.Handshake can be run a second time on the same net.Conn without losing buffered bytes."
    origin: lens:code-correctness
  - id: F2
    severity: BLOCKING
    class: design
    location: lymnet/peerengine/offer.go:243
    summary: A hub origin from the other machine keeps newlines and terminal escapes, so it can rewrite the hub and package lines the operator says yes to
    fix: "In ReadOffer refuse an offer whose hub origin holds any rune for which unicode.IsPrint is false, naming the offering machine and the way forward, and set offer.ReleaseKey to lymrelease.EncodeKey of the parsed key, since the base64 decoder accepts embedded newlines and approvalText prints the string. Add a row to TestOfferRoundTripsIntoTheApprovingRecord with an origin holding an ESC byte and a newline."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: design
    location: lymnet/peerengine/offer.go:47
    summary: The package name pattern admits a trailing hyphen, which apt-get install reads as remove, so an offered name such as openssh-server- makes the root script remove a package
    fix: "Change packageNamePattern to ^[a-z0-9][a-z0-9+.-]*[a-z0-9+.]$, which keeps names ending in + such as g++ and refuses a trailing hyphen, and add an openssh-server- case to the refused names in TestOfferRoundTripsIntoTheApprovingRecord. The apt-get suffix meaning is apt's documented behaviour; it was not run here."
    origin: lens:code-correctness
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/peercli/cli.go:291
    summary: "The --hubs help promises a default of the offer's hubs, but with --offer and no --hubs no hub is accepted and every offered hub is recorded as declined, which stops discovery asking again"
    fix: "Reword the flag help to say that the default applies only without --offer, and that with --offer or on a change of an approved peer the hubs named are the whole accepted set and every other one is recorded as declined."
    origin: lens:code-affected-set
  - id: F5
    severity: MEDIUM
    class: consistency
    location: docs/gate-farm.md:191
    summary: "gate-farm.md still says an approval takes no hub without --hubs, which is false for lym peer approve with no --offer"
    fix: "At docs/gate-farm.md:191 and at line 436 limit the statement to approve --offer and to a change of an approved peer, and say that approving a pending offer takes the offer's hubs the record does not list as declined unless --hubs names them."
    origin: lens:code-affected-set
  - id: F6
    severity: MEDIUM
    class: consistency
    location: docs/overview.md:1403
    summary: "overview.md still says the farm machine's operator installs the gate.farm.packages packages by hand"
    fix: "Say that an approval carries those packages and the toolchains' libraries into the peer setup script that lym peer start prints on the farm machine, as docs/gate-farm.md now says."
    origin: lens:code-affected-set
  - id: F7
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-daemon-wakeups.md:169
    summary: "The link loops in lymnet/peerservice/link.go are added to unboundedWaitFiles but not to the daemon-wakeups background's list"
    fix: "Add an entry for lymnet/peerservice/link.go: the reader blocks on Receive, the writer wakes at each recheck and Kick with sends at least a second apart, and it spawns nothing. In the discovery entry also name the Kick wake and the accept loop."
    origin: lens:code-affected-set
  - id: F8
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-peer-join.md:22
    summary: "The background says any pairing with a WSL distribution takes the token flow, while discovery pairs one WSL machine by having the other side dial it"
    fix: "Say that the distribution dials no one, so the other machine dials it, and that only two distributions take the token flow. At line 11 drop the machine of another user from the list of machines that run no discovery and say it is neither dialled nor answered."
    origin: lens:code-affected-set
  - id: F9
    severity: LOW
    class: design
    location: internal/peercli/approve.go:70
    summary: "A yes on a pending offer drops an accepted hub the new offer lacks, parking its port, and the shown text never says so"
    fix: "In approvePending, when --hubs is empty, keep the peer's accepted hubs beside the offer's undeclined ones, showing each kept hub with its recorded packages; in Approve keep a kept hub's recorded packages when the offer does not list its origin. When --hubs drops an accepted hub, name it in approvalText."
    origin: lens:code-correctness
  - id: F10
    severity: LOW
    class: design
    location: internal/peercli/approve.go:128
    summary: "--hubs values are matched against offer origins before trimming, so a padded value shows packages none while Approve records its packages for the root step"
    fix: "In approvePending trim each --hubs value and pass it through peerengine.StripOriginCredentials before approvalText and Approve."
    origin: lens:code-correctness
  - id: F11
    severity: LOW
    class: design
    location: lymnet/peerengine/record.go:273
    summary: "approve --offer leaves the pending offer of the same key, so a later change of slots takes the pending path, and two stale offers keep refusing it"
    fix: "In Approve, after a token approval too, remove the pending offers of the approved machine: call removePending for the token's offer, and in the two-offers case remove the other keys' offers of that machine as well."
    origin: lens:code-correctness
  - id: F12
    severity: LOW
    class: design
    location: internal/peercli/join.go:102
    summary: "On a machine that does not discover, join never reports that the peer does not approve it, and tells it to use the token flow even after a meeting"
    fix: "In joinLacks name the non-approving meeting whenever one exists, and name the token flow only when this machine does not discover and no meeting of the peer exists, since a WSL distribution is dialled and records meetings. Add the row to TestPeerJoin."
    origin: lens:code-correctness
  - id: F13
    severity: LOW
    class: design
    location: internal/peercli/join.go:115
    summary: "join names no approval for an approved peer whose pending offer asks for one, such as for a hub added later"
    fix: "Pass the pending offers to joinApprovals and name the approval on this machine when the record does not approve the peer or a pending offer of it exists."
    origin: lens:code-correctness
  - id: F14
    severity: LOW
    class: design
    location: lymnet/peerengine/record.go:266
    summary: "When the release pin fails after the record changed, the key stays marked, the pending offer stays and both verbs skip the relay key line, and the named way forward repairs none of it"
    fix: "In Approve run unmarkKey and removePending before returning the pin error, and in runApprove and approvePending call peerengine.SyncLinkLine whenever the returned record holds the peer, also when Approve returns an error."
    origin: lens:code-correctness
  - id: F15
    severity: LOW
    class: design
    location: lymnet/peerservice/exchange.go:26
    summary: "The long-lived link keeps the exchange's 10 s silence bound against a 5 s heartbeat that skips a tick after a sent frame, so a small delay drops a live link"
    fix: "Once the offers are traded, give the link a longer silence bound such as farmwire.DefaultTiming's minute; this needs a way in lymnet/farmwire to change a Conn's Silence, which conn.go does not offer today."
    origin: lens:code-correctness
  - id: F16
    severity: LOW
    class: design
    location: lymnet/peerservice/discovery.go:204
    summary: "An open link is checked only against the record, so it stays when the peer or this machine becomes tagged or the peer leaves the status"
    fix: "In refresh, off WSL, close every link whose remote address the newly set status does not admit, and close all links in the idle case that binds nothing."
    origin: lens:code-correctness
  - id: F17
    severity: LOW
    class: design
    location: lymnet/peerservice/discovery.go:314
    summary: "A Kick while a dial round runs is dropped by the dialling flag, against Kick's comment that it is kept, so a new approval can wait a minute for its link"
    fix: "Record a pending round when dialAll finds dialling set, and have the running round start once more with the current status's addresses before it clears the flag."
    origin: lens:code-correctness
  - id: F18
    severity: LOW
    class: design
    location: internal/peercli/approve.go:116
    summary: "undeclinedHubs compares declined packages in order while discovery compares them sorted, so a reorder lets a plain yes accept a declined hub"
    fix: "Compare the packages in undeclinedHubs as sorted slices, as hubAnswered does."
    origin: lens:code-correctness
  - id: F19
    severity: LOW
    class: design
    location: internal/peercli/verbs.go:340
    summary: "approve --offer prints nothing about releases when neither machine trusts a release key, though D13 says the approval prints it"
    fix: "In runApprove set release_note to noReleaseTravelsNote when a token was given, this machine trusts no key and the token names none; assert it in TestPeerVerbs."
    origin: lens:code-scope
  - id: F20
    severity: LOW
    class: consistency
    location: docs/gate-farm.md:181
    summary: "The description of the offer token omits the hubs and their packages, the hostless WSL login and that the release key may be absent"
    fix: "Add to the sentence that the token names each hub admitting the peer with its OS packages, that a WSL distribution's token names a login user and port and no host, and that a machine that trusts no key names none."
    origin: lens:code-affected-set
  - id: F21
    severity: LOW
    class: consistency
    location: docs/overview.md:419
    summary: "The internal/peercli line lists the lym peer verbs without the new join"
    fix: "Add join to the listed verbs, described as the groundwork verb that approves nothing."
    origin: lens:code-affected-set
  - id: F22
    severity: LOW
    class: consistency
    location: internal/peercli/link.go:51
    summary: "offerPackages and cmd/lym's farmPackages are the same function written twice, so the token flow and discovery can come to offer different packages"
    fix: "Export one function from internal/gateslot over its Config (cmd/lym and internal/peercli both import that package) and delete the two copies."
    origin: handler
  - id: F23
    severity: NIT
    class: design
    location: lymnet/peerservice/discovery.go:362
    summary: "All peers share the exchange warning key, so one succeeding peer ends the episode and a failing peer warns again at every recheck"
    fix: "Key the warning and its clearing by the peer's address."
    origin: lens:code-correctness
---

The verdict rests on F1 and F2.
Both are in what a machine does with data from another machine before or instead of the operator's approval.

### [BLOCKING] A link opens without proof of the peer's key

**Location:** `lymnet/peerservice/link.go:104` (`Discovery.link`), `lymnet/peerservice/exchange.go` (`discoveryToken`)

**Issue:** The frames are keyed by a public token, and `approvesPeer` compares only the name and public key the other side sent.
The public key is not secret: a host that says hello to `beta` under the name `alpha` gets `beta`'s offer, which holds `beta`'s key for `alpha`.
It can then send that offer to `alpha` as `beta`, answer `Approves: true` and hold `alpha`'s link, so D12's "A link stays open only between approved peers" does not hold.
The link can replace the real one and receives this machine's release pushes.
The same replay without a link replaces the pending offer of the same name and key, with another SSH destination, hubs or packages.
The pairing code covers only names, public keys and the release key, so it still matches.
In a WSL distribution every host the port proxy admits can do this.

### [BLOCKING] An offered hub origin can rewrite the approval text

**Location:** `lymnet/peerengine/offer.go:243` (`ReadOffer`), shown by `internal/peercli/approve.go` (`approvalText`)

**Issue:** `cleanOrigins` only trims and strips URL credentials, and `StripOriginCredentials` returns an origin that does not parse as it is.
`approvalText` prints each origin with `%s`, so escape sequences or newlines from the other machine can erase or forge the hub and package lines before the yes.

### [MEDIUM] A trailing hyphen in a package name removes a package

**Location:** `lymnet/peerengine/offer.go:47`

**Issue:** `openssh-server-` matches the pattern, dpkg holds no package of that name, and the peer setup script passes it to `apt-get install` as root.

### [MEDIUM] The --hubs help names a default the token path lacks

**Location:** `internal/peercli/cli.go:291`

**Issue:** `runApprove` passes no hubs with `--offer` and no `--hubs`, and `Approve` records every offered hub as declined, which `needsApproval` then treats as answered.

### [MEDIUM] gate-farm.md says no hub is taken without --hubs

**Location:** `docs/gate-farm.md:191` and `:436`

**Issue:** A pending-offer approval accepts the offer's undeclined hubs without the flag.

### [MEDIUM] overview.md still sends the operator to install packages

**Location:** `docs/overview.md:1403`

**Issue:** The diff moves the installation into the peer setup script and leaves this sentence.

### [MEDIUM] The link's waits are missing from the daemon-wakeups background

**Location:** `pattern/PATTERN-daemon-wakeups.md:169`

**Issue:** The test list gains `link.go` while the background lists only the discovery loop.

### [MEDIUM] The peer-join background misstates the WSL case

**Location:** `pattern/PATTERN-peer-join.md:22`

**Issue:** One WSL machine pairs through discovery, as `docs/gate-farm.md` and the meeting test show.

### [LOW] A plain yes can drop an accepted hub unannounced

**Location:** `internal/peercli/approve.go:70`

**Issue:** The default hubs come from the offer alone, and a hub absent from it, for instance one whose config did not read, is dropped without appearing in the shown text.

### [LOW] A padded --hubs value hides its packages from the yes

**Location:** `internal/peercli/approve.go:128`

**Issue:** `--hubs "a, b"` shows `b: none`, while `Approve` trims the value and records `b`'s packages.

### [LOW] A token approval leaves the pending offer

**Location:** `lymnet/peerengine/record.go:273`

**Issue:** `removePending` runs only for a pending-path approval, and `--offer` is the way forward the two-offers refusal names.

### [LOW] join drops the non-approval lack where this machine does not discover

**Location:** `internal/peercli/join.go:102`

**Issue:** The `!discovers` case comes first, and the documented WSL farm is such a machine.

### [LOW] join omits an approval a pending offer asks for

**Location:** `internal/peercli/join.go:115`

**Issue:** `joinApprovals` reads only the record and the meetings.

### [LOW] A failed pin leaves the approval half finished

**Location:** `lymnet/peerengine/record.go:266`

**Issue:** The later steps are skipped, and the mark left behind can remove an approved peer's key past the mark cap.

### [LOW] The link's silence bound is too tight

**Location:** `lymnet/peerservice/exchange.go:26`

**Issue:** The quiet gap can reach two heartbeat periods, which equals the silence bound.

### [LOW] A link outlives a tag or a removal from the tailnet

**Location:** `lymnet/peerservice/discovery.go:204`

**Issue:** A status change rebinds listeners and leaves open links, against D12's bound on tagged nodes.

### [LOW] A kick during a dial round is lost

**Location:** `lymnet/peerservice/discovery.go:314`

**Issue:** `dialAll` returns at once while `dialling` is set.

### [LOW] A reordered package list revives a declined hub

**Location:** `internal/peercli/approve.go:116`

**Issue:** `slices.Equal` here and the sorted comparison in `hubAnswered` disagree.

### [LOW] The token path omits the no-release note

**Location:** `internal/peercli/verbs.go:340`

**Issue:** Only `approvePending` sets `release_note`, and the token flow is the only one off a tailnet.

### [LOW] The offer token description is incomplete

**Location:** `docs/gate-farm.md:181`

**Issue:** The token now carries hubs and packages, may carry a hostless login and may carry no release key.

### [LOW] overview.md's peercli line lacks join

**Location:** `docs/overview.md:419`

**Issue:** The new verb is not listed.

### [LOW] The package set is computed by two copies of one function

**Location:** `internal/peercli/link.go:51`, `cmd/lym/hubfacts.go:91`

**Issue:** The two agree today, which answers the focus entry on F29, and nothing holds them together.

### [NIT] One warning key covers every peer's exchange

**Location:** `lymnet/peerservice/discovery.go:362`

**Issue:** The episode of one peer's failure is ended by another's success.

## Rejected

- A kick dials every status peer rather than only approved ones (card 9's bound): a status node carries no machine name to match the record by, the extra exchanges grant nothing and `Kick`'s comment states the behaviour.
- The pairing code leaves the SSH destination, hubs and packages unbound: D13 fixes what the code hashes; the forging it would allow is closed by F1's proof of the key.
- A status read that keeps failing keeps the last listeners: card 8 asks for a re-read, and an address that is gone takes no connection.
