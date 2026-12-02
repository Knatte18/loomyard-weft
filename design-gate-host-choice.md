# Each gate chooses where it runs: auto, local or farm

`gate-host-choice` · Task · enhancement, gate, farm · running · Code-Burler-Review

## Seen (2026-12-02)

A tier run goes to the farm whenever `gate.farm.enabled` is set and a farm is connected;
`farmchoice.go` then waits on the machine expected to finish first.
Nothing lets an operator or a caller choose the machine:
to run `septim-farm-trial`'s Neve side of a parity comparison, the run had to stop `lymfarm` on Septim over SSH.

## Operator decision (2026-12-02)

Every gate can be told where it runs, with `auto` as the default that places it where there is room and where it fits.
Septim is measured faster than Neve, so `auto` uses the farm when one is connected and has room.
Gates run from many places all the time, so `auto` stays the default everywhere;
`local` and `farm` are overrides for when someone asks for them, such as a measurement or a trial of the farm.

## Design

- One setting, `host: auto | local | farm`, set and inherited the way lym's other run settings are,
  such as `beam.pull_request` and a task's `account`:
  a task's value, else its project's, else P0's, which is the hub's default, `auto`.
  No value means inherit from the level above.
  No per-gate key (operator, 2026-12-02).
- A `--host` flag on `lym gate test` overrides it for one call.
- `auto` is today's choice in `farmchoice.go`: the machine expected to finish first.
- `local` never asks the farm.
- `farm` waits for a farm slot, and runs on this machine when no farm is connected, so a gate never waits on an absent farm.
