---
dispositions:
  - id: F22
    disposition: fixed-differently
    reason: "The follow-up card is made as proposed but appended as card 9, not inserted after card 2. Inserting it there renumbers cards 3 to 8, and the references in done card 1 and in the frozen overview cannot follow: lym loom validate-plan refuses both edits (done-card-edited, overview-frame-edited). No later card depends on the new card, whose After: is card 2 alone."
---

## Changes

### F22

The premise holds against the code read:
`hub.serve` records the held farm before `hub.provision` runs (`internal/farmlisten/accept.go:136-144`),
`hub.newRelay` relays while no cause is recorded (`internal/farmlisten/relay.go:111-144`),
and the farm queues that lease until a Provision (`internal/farmserve/connection.go:294-300`).

- New `_lym/plan/09-refuse-waiting-leases.md`, with its Card Index line in `00-overview.md`.
  `hub.provision` refuses every relay still waiting once `hub.update` returns true.
- The card adds two things to the proposal.
  A new `causeRefusal` words the refusal for both `hub.newRelay` and `hub.provision`.
  A farm with no recorded cause (the held-release report failed to send) is sent no answer, since its closed connection ends the lease.
- The card states the overview's tier0 budget with its own estimate, since the overview is frozen.
- The `fix` key's unverified fact, the named pipe's ordering: `digestOfPath` opens the file with `os.Open`
  (`internal/farmlisten/update.go:263-268`), which blocks on a pipe with no writer,
  and the farm end reads the lease request only after `hub.newRelay` registered the relay (`internal/farmlisten/relay.go:81-90`).
  That the test fails without the refusal is read from the code, not run: this round changes the plan only.

### Validator finding outside the review

`lym loom validate-plan` reported `create-already-exists` for card 7: card 2 landed `hub.repin` with another signature.
Card 7 now creates `hub.repinHeld`, which calls the landed `hub.repin`, and lists `hub.repin` under Uses.

## Self-check

- fix-consistency, LOW (frozen texts name pre-insert card numbers): fixed, by appending the card as card 9.
- fix-claims, LOW (card 7 said the next connection sends a repin for an unlinked machine): fixed.
- fix-affected-set: no findings.
- fix-proposal, MEDIUM (inserting after card 2 leaves stale numbers in frozen texts): fixed, by appending the card as card 9.

## Disputed

## Deferred

## Rulings
