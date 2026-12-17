# The caller pushes a new lym to its farm over SSH, checks it, and swaps back when it fails

`farm-release-swap-back` · Task · enhancement, farm, deploy, docs

Depends on: [`lymnet-farm-layer`](design-lymnet-farm-layer.md)

## Aim

A farm machine and the machines linked to it run overnight under full autonomy with no one watching.
A new lym on the farm must never strand it until the operator runs the peer setup script by hand.

## What holds today

The calling machine reaches the farm over SSH, but the login's forced command is the farm's own `lym`
(`lymnet/peerengine/linkline.go`), and a new release reaches the farm through that same `lym`.
A `lym` there that starts but cannot serve, or cannot take the next release, leaves no way in:
the fix the caller pushes next goes through the broken binary.
`PATTERN-lym-release`'s probe catches only a `lym` that fails to start.

## What to build

The calling machine drives the update, not the farm:

- The farm's login gets one path that runs no `lym`: a small root-owned script, written by the peer setup script,
  that takes a binary on stdin from the paired caller's key, checks it against the release signature the farm trusts,
  installs it beside the old one and swaps it in.
- On a deploy, the caller copies its verified release over that path, starts the farm server on it,
  and checks that the server serves within a bounded time: it starts, accepts the caller's peer link and reports its release.
- When the check fails, the caller copies back the release the farm ran before, which it keeps, and starts the server on it.
  It posts the failed release and the swap back to its hub's orch as a status line,
  and pushes no release older than or equal to the failed one to that farm again.
- The path takes only a release the farm's trusted key signed and runs nothing else,
  so it grants no more than the login already does.
- `docs/gate-farm.md` and `PATTERN-lym-release` describe the caller-driven update and the swap back.

## Tests

Extend the existing broad swap tests in `internal/farmserve` and `internal/farmlisten`,
`TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` and `TestAProbedReleaseIsInstalled`,
with a release whose server starts but fails the caller's check, and one that is unsigned.
