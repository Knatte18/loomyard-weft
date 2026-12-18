---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "The arbiter's ruling accepts the gap and builds no proof, so only the two sentences it names are left to write. Neither is in lymnet/peerservice/doc.go under Link or in pattern/PATTERN-peer-join.md under The WSL bound: a grep of both files for the claim wording finds nothing."
  - id: F2
    status: open
    answer: "The flags stay as the arbiter ruled, and the code is unchanged. The one line the ruling asks for under Discovery in pattern/PATTERN-peer-join.md is missing: the file holds no mention of the test-only flags or of loopback."
  - id: F3
    status: open
    answer: "Held by the parent, and no added entry is listed this round, so no title can be quoted to resolve it. The arbiter's ruling accepts the gap with no change, which leaves nothing to build. The code is unchanged and still matches the ruling."
  - id: F4
    status: resolved
    answer: "Discovers and ownUntagged in lymnet/tailnet/status.go return false when Self.UserID is 0. The row StatusWithNoUserIDAdmitsAndDialsNoPeer is in lymnet/tailnet/status_test.go, and the fixer red-checked it."
  - id: F5
    status: resolved
    answer: "debianPackagePattern in internal/langtable/machine.go is now the two-character form that peerengine's packageNamePattern holds."
  - id: F6
    status: resolved
    answer: "ownOffer in lymnet/peerservice/exchange.go leaves out a hub whose ValidPackageNames fails and warns once under hub-packages:<origin>. The step in meeting_integration_test.go (an invalid hub left out) wants the valid hub pending on the peer."
  - id: F7
    status: resolved
    answer: "MakeOffer in lymnet/peerengine/offer.go checks the packages and then calls ensureUnmarkedKey, which makes the key and clears its mark in one records.UpdateJSON under the pending lock, as DiscoveryKey does. No test provokes the window, and the finding named none as verifiable."
findings:
  - id: F8
    carries: F1
    severity: MEDIUM
    class: design
    location: lymnet/peerservice/doc.go:32
    summary: "The arbiter's ruling on F1 is not landed: doc.go under Link and PATTERN-peer-join.md under The WSL bound say nothing about a link and a release push going to whoever claims an approved peer's name and public key, and nothing that a received release still installs only once verified."
    fix: "Build only what the ruling leaves; it reads \"Accept the gap: a link and a release push go to whoever claims an approved peer's name and public key, which off WSL only the operator's own untagged tailnet machines can reach and in WSL is the reach D12's Bound already concedes; build no key-possession proof.\" In lymnet/peerservice/doc.go add one sentence under `# Link`, after the sentence that ends \"at most one per peer name.\", saying a link and a release push go to whoever claims an approved peer's name and public key, which off WSL only the operator's own untagged tailnet machines reach, and that a received release still installs only once lymrelease.Install verified it against the trusted key, newer and probed. In pattern/PATTERN-peer-join.md add the same one sentence under `### The WSL bound`, before `Held by review alone.`, saying that in WSL this is the reach the bound already concedes. Add no code and no key-possession proof. Both files are in the changes file, and doc.go is package peerservice with a doc comment only."
  - id: F9
    carries: F2
    severity: MEDIUM
    class: design
    location: pattern/PATTERN-peer-join.md:15
    summary: "The arbiter's ruling on F2 is not landed: PATTERN-peer-join.md under Discovery has no line saying the peer service mode's test-only flags bind and dial loopback addresses alone."
    fix: "Build only what the ruling leaves; it reads \"Keep the -test-listen, -test-peer and -test-recheck flags of the peer service mode: they admit loopback addresses only ... The pattern's bind clause holds for every non-loopback address. The fixer adds to pattern/PATTERN-peer-join.md under Discovery one line saying that the mode's test-only flags bind and dial loopback addresses alone, and nothing else.\" In pattern/PATTERN-peer-join.md add one bullet under `## Discovery`, after the bullet that reads \"The peer service reads `tailscale status --json` ...\", saying that the `lym farm peer-service` mode's test-only flags bind and dial loopback addresses alone. Change nothing in lymnet/farmserve/peerservice.go, whose peerServiceTestFlags already refuses any address that is not a loopback IP and port."
  - id: F10
    carries: F3
    severity: LOW
    class: decision
    location: lymnet/peerservice/discovery.go:232
    summary: A status read that fails with an error other than ErrNoTailscale keeps the old status, listeners and links, so a peer that left the tailnet stays admitted and linked while reads keep failing; the arbiter accepted this with no change, and no added entry is listed to resolve the held finding.
    fix: "Decision for the parent, who holds this finding. The arbiter ruled \"Accept the gap: after a failed tailnet status read other than no-tailscale, the last good status, its listeners and its links stand until a read succeeds, which D12's re-read on failure allows; no change.\" Choice one: accept the gap as ruled and leave the code, and the parent records that by an added entry whose title can resolve this finding. Choice two: count consecutive failed reads in `refresh` and, after a set number, clear the status, the links and the listeners as the idle branch does. Unverified that a new row fails once the count is removed; discovery.go was not re-read this round."
---

### [MEDIUM] The ruling on F1 has not landed in doc.go or PATTERN-peer-join.md

**Location:** `lymnet/peerservice/doc.go:32`

**Issue:** `link` and `pushRelease` still open a link and push a release to any peer that claims an approved name and public key.
The arbiter accepted that and asked for one sentence under Link in `lymnet/peerservice/doc.go` and one under The WSL bound in `pattern/PATTERN-peer-join.md`.
A grep of both files finds neither sentence.
The bound is therefore stated nowhere, so the focus question on this item is settled as no: the code opens the link on the claim, and the docs do not say so.

### [MEDIUM] The ruling on F2 has not landed in PATTERN-peer-join.md

**Location:** `pattern/PATTERN-peer-join.md:15`

**Issue:** `peerServiceTestFlags` and `meetOnTestAddresses` in `lymnet/farmserve/peerservice.go` let the shipped mode bind and dial a loopback address in place of the tailnet addresses it read.
`peerServiceTestFlags` refuses any address that is not a loopback IP and port, and both flags must be given together.
The arbiter kept the flags, and that code is not a defect.
The line the ruling asks for under Discovery is missing, so the declared pattern text still reads "only on this machine's tailnet addresses" with no exception stated.
The decision record carries the ruling, so how the change is resolved is recorded there.

### [LOW] A failed status read keeps the last good status (carried, held by the parent)

**Location:** `lymnet/peerservice/discovery.go:232`

**Issue:** The arbiter accepted the gap, so the code is unchanged and fits the ruling.
The finding is held by the parent, and no added entry is listed this round, so it can be resolved only by quoting such an entry's title.
It is carried unchanged for the parent.

## Rejected

- F4 to F7: the fixes are correct and no new defect shows on the changed hunks of `lymnet/tailnet/status.go`, `internal/langtable/machine.go`, `lymnet/peerservice/exchange.go`, `lymnet/peerengine/offer.go` and `lymnet/peerengine/pending.go`.
  The `StatusWithNoUserIDAdmitsAndDialsNoPeer` row and the `an invalid hub left out` step exist in the tests.
  I did not run the tests or the fixer's red checks.
