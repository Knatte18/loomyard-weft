## Goal

```markdown
## Operator decision (2026-12-24)

The operator said to start it (2026-12-25), with the rest of the work that needs no step of theirs.

## What is missing

A joined machine announces its name by multicast on the local network, and `lym peer join <machine>` then links it by name.
A Windows machine that runs lym in WSL under NAT networking does neither: the announcement stays on the virtual network inside Windows,
and it hears no other machine.
`docs/gate-farm.md` tells the operator to use `--ssh` with an address there.

The operator expects such a machine to be found by name as any other, with no address to look up (2026-12-24).
The case: a laptop outside the tailnet, on one local network with the farm machine, and no relay beside them.

## Wanted

- On the laptop, `lym peer join <user>@<machine>` links to the Windows machine by name, as it does to a Linux machine.
- After that one join the two find each other by themselves on any shared network, also at a new address.
- `lym peer list` on the Windows machine shows the machines heard on its local network.
- Nothing starts WSL or the farm unasked: the operator turns the farm on and off by hand (2026-12-25).

## Idea

Let the Windows side announce and listen for WSL.
On a farm machine the setup script makes `farm.ps1`, whose feed hands WSL the tailnet status each minute while the farm window is open, and points the SSH port at WSL.
On a machine that only sends, the task `lym tailnet feed` hands it over while the distribution runs.
The announcement must carry the port and the host key that a login through that port meets.
It must show nothing beyond what `lymnet/peerservice/multicast.go` announces today, and hearing one must still link nothing.

A change to the setup script means the operator runs it again, so carry its revision together with any other pending change to it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - wsl-started-after-stale-running-check (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
