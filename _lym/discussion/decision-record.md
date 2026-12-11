## Goal

```markdown
## Seen

The farm server on the farm machine dials the hub's listener on the caller's machine (`internal/farmserve`, `docs/gate-farm.md`),
so the caller must take an inbound TCP connection on the listener's port.
A managed work laptop whose firewall the operator cannot open, such as OSL-1046, can reach the farm machine over SSH on the same LAN,
but never takes that inbound connection, so it cannot use the farm at all.
The caller already opens SSH to the farm machine to start the server, so a route from the caller to the farm exists.

## Operator decision (2026-12-11)

The SSH transport is an option beside the direct dial, never a replacement.
A machine that takes inbound connections, such as one on a tailnet, keeps the direct dial and is used from anywhere as today;
a machine that takes none, such as a managed work laptop on the farm's LAN, chooses the SSH transport.

## Idea

Carry the farm's connection to the listener inside the caller's SSH session, so the caller needs only outbound SSH:
the caller keeps an SSH session to the farm machine with a reverse forward (`ssh -R`) of a port on the farm's loopback to the listener,
and tells the farm server to dial that loopback port.
A hub opts in per machine, such as with a `gate.farm.transport: ssh` key on the machine layer; the direct dial stays the default.
The SSH session's life follows the listener's, and a dropped session reconnects as the farm's dial loop does today.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - doc-switch-back-to-direct-leaves-loopback-listener (class consistency, severity MEDIUM, open in rounds 1)
  - merge-danger-door-two-way-despite-new-machine-key (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
