---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
findings:
  - id: F17
    carries: F2
    severity: BLOCKING
    class: design
    location: "_lym/plan/06-package-lines-name-peer-start.md"
    summary: "Card 6 sends the operator to `lym peer approve <hub machine>` for a package added after approval, but where no discovery runs (D17: off a tailnet, a tagged node, two WSL distributions) no pending offer ever exists, so the bare verb takes card 11's hubs-and-slots change: it records no package and, without `--hubs`, drops every accepted hub (`Approve` pins exactly the origins given)."
    fix: "In card 6, word the second way forward in both forms, for every line the card lists: the new approval of that hub on the farm machine is `lym peer approve <hub machine>` once discovery has recorded the hub machine's new offer, and off discovery it is a fresh `lym peer offer <farm machine>` token from the hub machine approved with `lym peer approve <hub machine> --offer <token> --hubs <every accepted origin> --slots <n>`. The sentence must say that `--hubs` names every origin already accepted, since `Approve` replaces the hubs with those given."
  - id: F18
    carries: F6
    severity: MEDIUM
    class: design
    location: "_lym/plan/11-approve-by-pairing-code.md#runApprove"
    summary: "`Declined` is recorded only by an approval with `Pending` (card 5), so a `--hubs` subset given by the hubs-and-slots change or with `--offer` still leaves the left-out hub unanswered: discovery records it as pending each minute, the next `--slots` change needs a terminal, and `approvePending` without `--hubs` takes every offered hub, a declined one included."
    fix: "In card 5, have `Approve` record as declined, on every path, each hub a `--hubs` subset leaves out: the offer's left-out hubs for a pending or token offer, and each hub the hubs-and-slots change drops, with that `AcceptedHub.Packages`. In card 11, have `approvePending` without `--hubs` take the offer's hubs less those the peer's `Declined` lists with unchanged packages, and keep `--hubs` as the way to accept a declined one. Add a card 5 row: a hubs-and-slots change that drops one of two accepted hubs lists it in `Declined`."
  - id: F19
    severity: BLOCKING
    class: design
    location: "_lym/plan/05-approve-from-pending.md#TestOfferRoundTripsIntoTheApprovingRecord"
    summary: "Card 5's new `--hubs` row asserts `needsApproval`, which card 8 creates later, unexported, in `lymnet/peerservice`; card 5's test in `peerengine_test` cannot compile, at its own gate or after."
    fix: "In card 5's test list, delete the clause saying `needsApproval` of the same offer then holds no pending offer, and keep the assertion that the other hub is recorded as declined, naming its origin and packages. Card 8's `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` already has the row that a hub left out with `--hubs` records no pending offer at the next exchange. Unverified that this row fails once the declined branch of `needsApproval` is broken."
  - id: F20
    severity: BLOCKING
    class: design
    location: "_lym/plan/02-offer-public-data.md#TestPeerVerbs"
    summary: "Card 2's new `TestPeerVerbs` row asserts that `approve --offer` records the offer's packages, but `AcceptedHub.Packages` and the code that records it are card 5's, which comes after card 2; card 2's gate cannot pass."
    fix: "In card 2, end that row at the read back: the offer token of a harness whose live hub names the peer and the packages `git` and `libssl-dev` reads back through `ReadOffer` with that hub. Move `approve --offer with that token records the packages` to card 11's `TestPeerVerbs` rows, which card 11 already targets and which runs after card 5. Unverified that the moved assertion fails once the recording is broken."
  - id: F21
    severity: BLOCKING
    class: design
    location: "_lym/plan/08-offer-exchange.md#needsApproval"
    summary: "`needsApproval` ignores the offer's release key, so where two machines approved each other with no key and one then makes one, no pending offer appears: D13's `new approval after one side has made a key` is uncarried, and the bare `lym peer approve <machine>` that card 11's `release_note` points at takes the hubs-and-slots change, which pins nothing and drops the hubs not named."
    fix: "In card 8, give `needsApproval` a third parameter, whether this machine trusts no release key (`lymrelease.Trusted` over `Discovery.Dirs.Release`), update its Create signature, and make it true also when that holds and the offer names a `ReleaseKey`; say so in the Intent. Card 11's routing then sends the approval to `approvePending`, which shows the key and pins it on the yes. Add a row to `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`: two machines with no release key approve each other, a key is stored on one with `lymrelease.StoreKey`, and the next exchange records a pending offer of it on the other."
  - id: F22
    severity: BLOCKING
    class: design
    location: "_lym/plan/10-release-link.md#Discovery.link"
    summary: "Round 1's fix dropped `once` from the push, so each recheck resends the whole `lym` and plugin tar to a peer that installs nothing and records nothing: a dev build, a machine trusting no key or another key, or an install failing outside the probe. `Install` returns nil for the first three, breaking D13's `no release travels between the two until both trust one key`."
    fix: "In card 10, add `ReleaseKey string` (`json:\"release_key\"`) to `PeerLink`: the key this machine trusts when it installs releases (`lymrelease.Trusted` reports one that is not `Own`, and `Host.Production`), empty otherwise. A side sends a release only when the peer's latest `ReleaseKey` equals `lymrelease.EncodeKey` of the key its own held release verified against, and sends each serial at most once per link. `TestDecodePairing` pins the field. Also state that `receiveRelease` calls `lymrelease.Decide` and counts an install only for `DecisionInstall` followed by a nil `Install`, since a nil error alone does not mean installed and must not raise `ErrInstalled`; drop the closing paragraph's claim that an approval requires the two keys to match."
  - id: F23
    severity: BLOCKING
    class: design
    location: "_lym/plan/10-release-link.md#peerServiceTestFlags"
    summary: "Card 10's tier1 test cannot run as specified: its real processes recheck every `statusRecheck` (one minute), so `by the next recheck` waits out a production duration (PATTERN-test-speed), and their default dialer connects between loopback addresses from `127.0.0.1`, which the built status does not list, so `Admits` closes each connection to a listener on another address."
    fix: "In card 10, add a third test-only flag `-test-recheck <duration>`, floored at one second as `-test-backoff` is, under which `Discovery.After` waits at most that long, and have the test flags set `Discovery.Dial` to a dialer whose local address is the `-test-listen` host. Update `peerServiceTestFlags`' Create signature to return the duration, name the flag in `refuseUnknownMode`, `RunMode`'s doc comment and the Bound sentence, and have the tier1 test pass it, at two seconds, so a kick beside a recheck stays clear of the one-second floor between link frames."
  - id: F24
    severity: BLOCKING
    class: design
    location: "_lym/plan/10-release-link.md#peerServiceTestFlags"
    summary: "`-test-listen` and `-test-peer` take any address, so the production binary can listen off the tailnet and dial any host, with the user and tag checks skipped, and send it this machine's offer with its hub origins; D12 and the declared PATTERN-peer-join hold discovery to tailnet addresses."
    fix: "In card 10, have `peerServiceTestFlags` refuse a `-test-listen` or `-test-peer` whose host is no loopback IP literal, such as `-test-listen 0.0.0.0:42099`, with the usage exit and the way forward `run lym farm peer-service with no flags`, and add to the Bound sentence that the flags reach loopback addresses alone."
---

### [BLOCKING] Card 6's way forward drops hubs where no discovery runs (carries F2)

**Location:** `_lym/plan/06-package-lines-name-peer-start.md`
**Issue:** Card 8 now records a pending offer for a new package, so a discovering pair is served.
A pair on the token flow gets no pending offer, and card 11 keeps "today's hubs-and-slots change" for an approved peer with none.
In `lymnet/peerengine/record.go`, `Approve` with no token takes `approval.Hubs` as the whole list, and `ownUserOfferNote` in `internal/peercli/verbs.go` says an approval without them drops the hubs.

### [MEDIUM] A left-out hub is still asked again on two approval paths (carries F6)

**Location:** `_lym/plan/11-approve-by-pairing-code.md#runApprove`
**Issue:** Card 5 records `Declined` for "an approval with `Pending`" alone.
Card 11 claims that changing an approved peer's `--hubs` needs no terminal, but a narrowing there leaves a hub `needsApproval` cannot answer.
`approvePending` takes "the offer's hubs otherwise", so the next yes accepts it again.

### [BLOCKING] Card 5's test calls a later card's unexported function

**Location:** `_lym/plan/05-approve-from-pending.md#TestOfferRoundTripsIntoTheApprovingRecord`
**Issue:** `needsApproval` is `plan:lymnet/peerservice#needsApproval`, created by card 8, which lists card 5 under `**After:**`.

### [BLOCKING] Card 2's test needs card 5's package recording

**Location:** `_lym/plan/02-offer-public-data.md#TestPeerVerbs`
**Issue:** Card 2's Edit list has no `AcceptedHub`; card 5 adds `Packages` to it and makes `Approve` set it.

### [BLOCKING] A release key made after approval is never offered for pinning

**Location:** `_lym/plan/08-offer-exchange.md#needsApproval`
**Issue:** The offering machine's public key and hubs are unchanged when it gains a release key, so `needsApproval` is false.
D13 says the pair gets trust from "`lym machine release trust` or a new approval after one side has made a key".

### [BLOCKING] The link resends a whole release every recheck

**Location:** `_lym/plan/10-release-link.md#Discovery.link`
**Issue:** The send condition compares serials only.
`Decide` in `lymnet/lymrelease/decide.go` answers `DecisionNone` or `DecisionDev` for a receiver that takes nothing, `Install` returns nil and records no refusal, and the receiver's `ReleaseRunning` never moves.

### [BLOCKING] The release link's tier1 test cannot connect or finish in budget

**Location:** `_lym/plan/10-release-link.md#peerServiceTestFlags`
**Issue:** The flags shorten no interval, and they name no dial source.
`ip route get 127.0.0.3` on this machine answers `src 127.0.0.1`.
Card 8's own meeting test binds each `Dial` seam's local address for this reason; card 10's processes have no such seam set.

### [BLOCKING] The test flags are unbounded

**Location:** `_lym/plan/10-release-link.md#peerServiceTestFlags`
**Issue:** The stated bound says the flags change which addresses the service meets on, and limits none of them.
Farm modes run ahead of the cobra root, so no tent or strand check stands before them.

## Rejected

Seen, and not raised: this incremental round takes a new finding only at BLOCKING and only on a changed hunk.
The first three are BLOCKING-grade on unchanged lines and are for the parent to weigh:

- The farm login bakes in the trusted key when `lym peer start` writes the peer setup script (`renderSetupScript` passes it to `LoginScript`).
  D13 pins on the yes, after that root step, so the login keeps refusing `release-install` and the hub's deploy over SSH fails (`lymnet/farmlisten/deploy.go`, `installOn`, falls back to the link only for a login that knows no such word).
  Nothing names the script as lacking. Card 5.
- `*farmwire.Conn` exists only through `farmwire.Handshake`, which needs a shared token.
  Discovery has none, and cards 8 and 10 name neither a token nor another frame codec, while card 10's `link` and `SendRelease` take that type.
- Card 8's `statusRetry` rereads a failing status every ten seconds with no back-off, against `PATTERN-daemon-wakeups`.
- Card 12 names the token flow on a WSL distribution before any meeting, though D12 has the other machine dial it.
- Below BLOCKING: `--offer` now records a token's packages, which root installs, with no display before it (cards 2, 5, 11).
- Below BLOCKING: no card says the hello's name is validated before `DiscoveryKey` makes files under it; card 4 lists `validateMachineName` under Uses.
- Below BLOCKING: a peer's hub origins reach the terminal question unfiltered, control characters included (cards 2 and 11).
- Below BLOCKING: a re-approval from a pending offer resets the slot cap to the flag's default of 1 (card 11).

Focus entries settled with no defect:

- An approval cannot record another offer than the one shown: `PendingDigest` covers the whole offer.
- Both offer paths fill hubs and packages, and a package name is checked at `BuildOffer`, `ReadOffer`, `checkOffer` and `approvedPackages`, so each entry to the root script is covered.
- A hub or release added after a link opened reaches the peer, and a revoke closes the link.
- Card 10's flags keep the test off the farm user, the real policy file, WSL detection and `tailscale`.
