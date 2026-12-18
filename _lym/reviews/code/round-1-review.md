---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: lymnet/peerservice/link.go:462
    summary: "A link opens on the machine name and public key the peer claims in its offer; the frames are keyed with the public discovery token, so nothing proves the peer holds the approved entry's private key, and a link receives this machine's pushed release."
    fix: "Decision for the parent. Choice one: accept the gap as inside D12's bound (off WSL the source address is the tailnet's own-user check, and in WSL D12 already concedes any tailnet member the proxy admits), and say so in lymnet/peerservice/doc.go under Link and in pattern/PATTERN-peer-join.md under The WSL bound, naming that a link and a release push go to whoever claims an approved peer's name and public key there. Choice two: build a proof of key possession into the link step before pushRelease sends anything, for example a signature by the peer's offered key over both hellos, checked in `link` before RecordMeeting records Linked. Unverified: whether farmwire carries a signature frame; none is in the diff, and farmwire's frame list was read only through the diff."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: lymnet/farmserve/peerservice.go:276
    summary: "The production `lym farm peer-service` mode takes -test-listen and -test-peer flags that make discovery bind and dial loopback addresses in place of the tailnet addresses it read, which PATTERN-peer-join (discovery only on tailnet addresses) and D12's bind criterion rule out for the shipped program."
    fix: "Decision for the parent. Choice one: accept the flags as the same precedent the serve mode's -test- flags set (refuseUnknownMode's text cites it), since peerServiceTestFlags admits loopback addresses only and the mode still takes the peers-directory lock, and record that ruling so the pattern's bind clause reads as bound to the tailnet outside this loopback exception. Choice two: keep the bind off every flag in the shipped program, for example by having meetOnTestAddresses run only when an environment variable that no unit file sets is present, or by moving the two-service release test to a test-built entry point. Unverified: whether internal/farmlive can reach a non-flag seam, since lymbin.BuildWithLDFlags builds the production lym that test needs for release installs."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: lymnet/peerservice/discovery.go:232
    summary: "A status read that fails with an error other than ErrNoTailscale returns statusRetry and keeps the old status, listeners and links, so a peer that left the tailnet stays admitted and linked for as long as reads keep failing."
    fix: "Decision for the parent. Choice one: accept that the last good status stands for a failed read and say so in the Run doc comment and in lymnet/peerservice/doc.go under Discovery. Choice two: count consecutive failed reads in `refresh` and, after a set number, call setStatus(tailnet.Status{}), closeLinksNotAdmitted(func(netip.Addr) bool { return false }) and bind(nil) as the idle branch does, with a row in the discovery test that scripts failed reads in statusScript. Unverified that the new row fails once the count is removed."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/tailnet/status.go:251
    summary: "Discovers and ownUntagged compare UserID values, so a status whose Self and peers all lack the field (UserID 0 on both) treats every untagged peer as the operator's own user and admits and dials it."
    fix: "In lymnet/tailnet/status.go make `Discovers` return false when s.Self.UserID == 0, and make `ownUntagged` return false when s.Self.UserID == 0, so an unreadable user never matches. Add a row to the tests table of TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers in lymnet/tailnet/status_test.go: Self with addresses and UserID 0, one online untagged peer with UserID 0, asked its address; want no discovery, no dials, not admitted. The package is `tailnet` and both functions are in the file named. Unverified that the row fails once the guard is removed; it does by the comparison read in ownUntagged."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/langtable/machine.go:58
    summary: "The Debian package name patterns disagree: langtable's debianPackagePattern accepts a one-character name and peerengine's packageNamePattern requires two, so a package name the language row accepts makes BuildOffer and ReadOffer refuse the offer."
    fix: "In internal/langtable/machine.go change debianPackagePattern to `^[a-z0-9][a-z0-9+.-]*[a-z0-9+.]$`, the form lymnet/peerengine/offer.go:106 holds (a Debian package name has at least two characters), and keep its comment about the trailing hyphen. Unverified: whether a langtable test row or shipped language row names a one-character package; search internal/langtable for such a row before the change and drop or correct it."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/exchange.go:176
    summary: "One hub whose gate.farm.packages names an invalid package makes BuildOffer, called by ownOffer, fail for every hub and every peer, so every discovery exchange ends and no offer reaches any peer, while the hub facts reader leaves a broken hub out so it hides no other."
    fix: "In lymnet/peerservice/exchange.go `ownOffer`, leave a hub out of request.Hubs when its packages are not valid names and warn once through warnOnce under a key naming the origin, so the other hubs still reach the peer. For that, export from lymnet/peerengine/offer.go a function such as `ValidPackageNames(names []string) bool` over packageNamePattern, since checkPackages is unexported and peerservice is another package. Keep BuildOffer's refusal and `lym peer offer`'s use of it as they are. Add a case to the exchange rows of lymnet/peerservice/discovery_test.go or meeting_integration_test.go with one valid and one invalid hub, wanting the valid hub pending on the peer. Unverified that the case fails once the filter is removed; it does by BuildOffer's refusal."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/offer.go:221
    summary: "MakeOffer makes the key outside the pending lock and unmarks it afterwards, so a discovery exchange that runs between the two can still append a mark for a key a token was handed out for, which the cap on marks may later remove."
    fix: "In lymnet/peerengine/offer.go `MakeOffer`, create the key and clear its mark in one records.UpdateJSON on dirs.PendingPath() and dirs.pendingLockPath(), the way DiscoveryKey holds the pending lock around ensurePeerKey, then call BuildOffer; unmarkKey's separate read-then-update goes. Package peerengine, so ensurePeerKey, unmarkKey and the lock path are visible. Unverified: a test that provokes the window; TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys' handed-out row covers the sequential case only."
---

### [MEDIUM] A link opens on a claimed name and key

**Location:** lymnet/peerservice/link.go:462
**Issue:** `link` records the meeting and opens the link when the record approves the machine name and public key the peer's offer names, and `pushRelease` sends the release when the peer's own link frame names the sender's release key. Both are claims in frames keyed with the public `discoveryToken`. In a WSL distribution the proxy hands the service any tailnet member, so such a member can claim an approved peer's name and public key, which are public data in every offer, and take a pushed release. D12 says a link stays open only between approved peers; the code establishes it by claim.

### [MEDIUM] The shipped peer service mode can bind a non-tailnet address

**Location:** lymnet/farmserve/peerservice.go:276
**Issue:** `peerServiceTestFlags` and `meetOnTestAddresses` let `lym farm peer-service` listen on and dial loopback addresses with a built status that lists the dialled address as the operator's own user. PATTERN-peer-join, read in its declared text, binds discovery to tailnet addresses, and D12's criterion says the service binds no address outside the tailnet addresses it read. The flags are loopback-only and follow the serve mode's -test- flags, but they sit in the production program.

### [LOW] A failed status read leaves the old admission standing

**Location:** lymnet/peerservice/discovery.go:232
**Issue:** On a read error other than ErrNoTailscale, `refresh` keeps the status, the listeners and the open links and tries again in ten seconds. A peer removed from the tailnet stays admitted until a read succeeds. D12 re-reads on failure and is silent on what holds meanwhile.

### [LOW] An absent UserID fails open

**Location:** lymnet/tailnet/status.go:251
**Issue:** `ownUntagged` is true for any untagged peer whose UserID equals Self's, and a missing field reads as 0 on both. The contract test checks the field exists in the real output only, so a tailscale that drops it would admit every peer.

### [LOW] The two Debian package patterns disagree

**Location:** internal/langtable/machine.go:58
**Issue:** The language table's pattern accepts a one-character name, and the offer's pattern refuses it, so a name the table passes makes every offer naming it fail.

### [LOW] One invalid package name stops every offer

**Location:** lymnet/peerservice/exchange.go:176
**Issue:** `ownOffer` hands all the hubs to BuildOffer, whose checkPackages refuses the whole offer for one bad name. Every exchange then ends with "build this machine's offer", and no peer learns of the valid hubs.

### [LOW] A handed-out key can be marked after its mark was cleared

**Location:** lymnet/peerengine/offer.go:221
**Issue:** The key is created outside the pending lock in BuildOffer, and `unmarkKey` reads the store and returns when it holds no mark. A discovery exchange that appends its mark after that read leaves the handed-out token's key marked, so the 256 cap can remove it. The window is narrow.

## Rejected

- Scope finding S1, the `Declined` list in the peer record (lens code-scope): plan card 5-approve-from-pending, lines 64 to 66, asks for `Peer.Declined` and card 8 for `needsApproval` to read it.
- Scope finding S2, the per-link frame rate limit (lens code-scope): plan card 10-release-link, line 76, asks for ending a link whose peer sends offer or link frames more often than once a second.
- Unbounded hub, package and name counts in a received offer (lens code-correctness #7): a frame is capped at 64 KiB by `farmwire.MaxFrameBytes` and the store at 64 offers, so the store stays within a few MiB; every package name is held to a Debian name pattern before it can reach the root script.
- The code-affected-set lens reported no finding. I checked the four shortened PATTERN lines and the PATTERN-peer-join line against the declared text and found each verbatim in PATTERN.md, with every dropped clause present in the entry's background file.
