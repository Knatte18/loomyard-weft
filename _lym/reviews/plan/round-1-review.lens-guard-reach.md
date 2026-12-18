```yaml
lens: guard-reach
outcome: reported
```

guard-reach: whether each guard, refusal or branch cards 1–12 add can be reached, and whether what it guards recurs on an unguarded path.

**Per guard, reachable or not**

- **Card 1:**
  - `ErrNoTailscale` on a missing program: reachable.
  - `Discovers` false for a tagged self or a self with no address: reachable, since a status read while tailscale has no address yet holds none.
  - `Admits` refusal of another user's or a tagged peer: reachable off WSL.
- **Card 2:**
  - `BuildOffer`'s `checkPackages` refusal: reachable. `gateslot` validates no package name (keynames.go:63 is only the key), so a bad `farm.packages` value reaches it.
  - `ReadOffer`'s empty-origin and package-name refusals: reachable from any network or `--offer` token.
  - `checkOffer`'s hostless-destination refusal: reachable only through `--offer` with a WSL token made without `--ssh`. A pending offer is never hostless, because the dialler fills the host and WSL never dials.
  - `OfferLogin`'s no-recorded-port refusal: reachable through `lym peer offer` before `lym peer start`. In discovery it is reachable only if the record lost its port.
- **Card 3:** the `PairingCode` refusal of two different release keys is reachable from `approvePending`: a pending key against this machine's trusted key.
- **Card 4:**
  - `ErrPendingFull`: reachable off WSL. One same-user address can fill its 8 slots by sending hellos and offers under many names.
  - Per-source cap, expiry and `dropMarkedPastCap`: reachable.
- **Card 5:**
  - `takePending` with no pending offer: reachable only in a race (expiry or eviction between show and yes), since `approvePending` refuses "none" first.
  - `ErrTwoPendingOffers` in `Approve`: reachable only in a race, since `approvePending` refuses two first.
  - The `PendingKey` mismatch refusal ("a newer offer replaced the shown one"): the state it names cannot occur through replacement (finding 1).
  - The no-token refusal of an unapproved peer: unreachable from verbs. It is declared a wiring guard, so no finding.
  - The failed-pin-after-record refusal: reachable on an I/O failure.
  - `checkOffer`'s other-machine refusal: reachable through a token, unreachable on the pending path because `takePending` filters by machine. Harmless.
  - `LackingRootSteps` on a lacking approved package: reachable on a farm-user machine.
- **Card 7:** the reader's per-hub Warn-and-skip and the stand-in's unknown-name error: reachable.
- **Card 8:**
  - Nil `Status` off WSL, nil `WSLAddress` in WSL: wiring guards, fine.
  - `Admits` close-before-read: reachable.
  - A hello naming this machine: reachable. The same check does not recur on the offer's `Machine` (finding 4).
  - `ErrPendingFull` logging and `needsApproval`: reachable. The routing that follows `needsApproval` misbehaves (findings 2 and 3).
- **Card 9:** nil `Host.HubFacts` fail-loud: wiring guard. The discovery restart after an error: reachable.
- **Card 10:**
  - The both-approve gate: reachable at link open only. It does not recur for the link's life (finding 5).
  - The serial-above-running-and-refused check: reachable.
  - The other-frame-type end and the one push per link: reachable.
  - `ErrInstalled` routing: reachable.
- **Card 11:**
  - Strand, tent and no-terminal refusals, the none or two pending refusal and the `PairingCode` refusal: reachable.
  - The routing branch "approved peer with a pending offer goes to `approvePending`" is reached in states the card says it is not (finding 3).
- **Card 12:** the tent refusal and starting only a peer service with `PeerService` set: reachable.

**Findings**

1. **BLOCKING, design.** Card 5 `takePending` and `PendingKey`, with card 11 `approvePending`.
   - The guard against an offer replaced since the code was shown cannot fire on a replacement.
   - Card 4 replaces in place only an offer of the same machine *and* public key. An offer under another key becomes a second pending entry, so the shown one stays, and `ErrTwoPendingOffers` or the `PendingKey` match is what triggers.
   - The real replacement path, same key with other hubs, packages, SSH or release key, passes `PendingKey` unguarded. `Approve` then records packages and SSH and pins a release key the operator was never shown.
   - In WSL any connection the proxy lets in can send such an offer, since the public key is public data.
   - Evidence: 04-pending-store.md:46; 05-approve-from-pending.md:42-44, 53, 60; 11-approve-by-pairing-code.md:46.
   - Fix: bind the yes to the whole shown offer, such as a digest of the offer or the pairing code, not to `PendingKey` alone.
2. **BLOCKING, design.** Card 8 `needsApproval`, card 5 package recording and card 6's wording: a package a hub adds after approval never reaches the record or the root step.
   - `needsApproval` is false when the key and every origin are already accepted. A new package on an accepted hub therefore makes no pending offer.
   - Card 6's named way forward, `lym peer approve &lt;hub machine&gt;` with no `--offer`, is routed by card 11 to the no-token hubs-and-slots change. That path keeps the old packages ("a kept hub with no new offer keeps its packages").
   - So the branch that should run the root step again for a later package, as the F15 decision accepting D9 requires, is unreachable.
   - Evidence: 08-offer-exchange.md:79; 05-approve-from-pending.md:60; 06-package-lines-name-peer-start.md:22; 11-approve-by-pairing-code.md:36.
3. **MEDIUM, consistency.** Card 11 `runApprove` routing: the claim that a `--hubs` or `--slots` change of an approved peer needs no terminal does not hold.
   - After an approval with a `--hubs` subset, card 5 removes the pending offer. But the peer's next exchange names hubs the record does not accept, so `needsApproval` records a pending offer again every recheck.
   - Any later `lym peer approve &lt;peer&gt; --slots n` then routes to `approvePending` and needs a terminal and a yes, which the card states never happens.
   - The same holds while any pending offer under another key sits under an approved peer's name.
   - Evidence: 11-approve-by-pairing-code.md:36-37; 08-offer-exchange.md:79; 05-approve-from-pending.md:46.
4. **MEDIUM, design.** Card 8 `exchange`: the guard that ends a hello naming this machine does not recur on the offer, and nothing binds the hello name to the offer's `Machine`.
   - The key is made and marked for the hello name, and the offer is built for it. The recorded offer is whatever `ReadOffer` returns, possibly under another name or this machine's own.
   - So keys and marks pile up under names no pending offer holds.
   - Evidence: 08-offer-exchange.md:73-75, 78.
5. **MEDIUM, design.** Card 10 `link`: the both-approve gate is checked once, at open, and does not recur while the link lives.
   - A revoke, or an approval replaced under another key, leaves an open link that "stays open until either side ends", contrary to D12's "a link stays open only between approved peers".
   - Evidence: 10-release-link.md:62-65; decision-record.md:110.
6. **MEDIUM, design.** Cards 2 and 5: the package-name guard sits only at `BuildOffer` and `ReadOffer`, while what it protects recurs unguarded.
   - `takePending` reads offers back from `pending.json`. `Approve` runs only `checkOffer` on them, and `checkOffer` does not call `checkPackages`.
   - `approvedPackages` reads them from the record into `WriteRootSteps`, also with no check.
   - The root script expands `$missing` unquoted into `apt-get install` as root, so a name with a space or a leading `-` from a store or record written by any other route becomes an apt option.
   - Evidence: 05-approve-from-pending.md:47, 62-63; peer-start-root-steps/lymnet/peerengine/setup.go:339-342.
   - Fix: run `checkPackages` in `checkOffer`, or in `approvedPackages` and `WriteRootSteps`.

**Tool calls**
1. Searched `gateslot` for package-name validation and the dependency worktree's `setup.go` for how packages reach the root script. The manifest held neither `gateslot`'s config code nor the dependency's rendered script.
2. Read the dependency's `setup.go` lines 336–346 for the install loop's quoting, which the first search showed only in part.

No throwaway repositories created.
