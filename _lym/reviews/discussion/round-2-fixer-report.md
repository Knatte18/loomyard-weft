---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, discussion round 2

## What changed

All changes are in `_lym/discussion/decision-record.md` unless another file is named.
No code and no test changed, so no gate ran and nothing was red-checked.

- **F1:**
  - D3's proof is now a signed exchange of fresh X25519 shares, bound to both names, both public keys and the dialling side.
    Every frame after the two proofs is encrypted and authenticated with keys from that exchange.
  - D3's Bound says what a relaying process can still do: relay or cut a connection,
    or strip the proof, which leaves a link that carries signed releases alone.
  - D15 names the shares and signatures as the added fields, and says that encryption starts only after both proofs.
  - D6's Rationale and the first Constraint keep that today's `farmwire` does not encrypt.
  - The D3, D4 acceptance bullet covers a changed frame and a proof used on another connection.
  - Of the two choices the review left open, the record takes the signed exchange and not TLS 1.3.
- **F2:**
  - D15 adds the start of a farm listener and the start of an own-user farm server as restarters of today's peer service.
  - It says that the deploy's check follows every production deploy that installed `lym`.
  - It says where a start with no terminal names its way forward, and the Review bullet names the two starts.
  - The fact the review left unverified, `systemctl --user` inside the namespaces, is not relied on:
    `lymnet/farmserve/modesownuser.go` replaces the server's first process with the installed `lym` after an install,
    so the new build's code runs there before `EnterOwnUser`.
- **F3:**
  - D7 keeps a release only when the installed `lym` hashes to its manifest and the farm user's server reported running it.
  - The peer service records the serial the server reports, so the next installer can read it.
  - On the signing machine the deploy takes the copy before it puts the new `lym` in place.
- **Outside the findings:** the parent's added entry orders the second Open risks bullet removed, so it is removed.
  The matching line of the Question ledger in `_lym/discussion/support-log.md` now reads as answered.

## Self-check

All four forks reported.

- fix-consistency, LOW, D15's deploy sentence reads as a restart at every deploy: fixed.
  The deploy checks for a service with no recorded build.
- fix-consistency, LOW, D15's list of what ends the wait lacks two restarters: fixed-differently.
  The sentence now points at the other steps of the section, so it repeats no list.
- fix-consistency and fix-claims, LOW, D6's reason for encrypting is too wide for SSH: fixed.
  It now speaks of a tailnet address alone.
- fix-claims and fix-way-forward, MEDIUM, not every gate call starts a listener: fixed.
  D15 no longer names a gate call, and names `lym peer join` as the step the operator can always take.
- fix-proposal, MEDIUM, a dev build would restart the production peer service to no effect: fixed.
  D15 limits every restart there to the installed production `lym`, or to the deploy that installed it.
- fix-way-forward, LOW, no bullet covers a later upgrade of a farm with no kept copy: fixed.
  D7 extends the first upgrade's rule to it.

The changes made after the forks returned were not checked by a second fork pass.

## Disputed

## Deferred

## Handed to the parent

## Rulings
