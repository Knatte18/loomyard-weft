# A farm swaps back to its previous release when a new one breaks it

`farm-release-swap-back` · Task · enhancement, farm

Depends on: [`peer-service-pairing`](design-peer-service-pairing.md), [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md)

The farm machine and the linked machines should run overnight under full autonomy with no one watching.
A lym release that leaves a farm unable to take the next release stops that farm until the operator runs the peer setup script as root by hand.

## What holds today

`PATTERN-lym-release` makes a receiver install only a verified, newer release, and probe the new `lym` before it replaces the old.
A release that fails the probe installs nothing.

## The gap

A release that passes the probe can still break the farm after the swap:
the restarted server fails to start, refuses every link, or cannot take a newer release.
No step brings back the release it ran before, so the farm stays down, and every gate call falls back to the caller's own machine.

## What to build

- Keep the release a farm ran before each swap.
- After a swap, the farm checks that its server serves again within a bounded time:
  it starts, accepts a peer link, and can report its release.
- When that check fails, the farm swaps back to the kept release and restarts on it.
- The farm reports the failed release and the swap back to the caller over the peer link,
  so the caller's hub posts it to its orch as a status line.
- A caller holds back the release it pushes to a farm that swapped back from it, until a newer release exists.

## Tests

Extend the existing broad swap tests in `internal/farmserve` and `internal/farmlisten`,
`TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` and `TestAProbedReleaseIsInstalled`,
with a release that passes the probe but whose server fails after the swap.
