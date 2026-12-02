# Each gate chooses where it runs: auto, local or farm

`gate-host-choice` · Note · enhancement, gate, farm

## Seen (2026-12-02)

A tier run goes to the farm whenever `gate.farm.enabled` is set and a farm is connected;
`farmchoice.go` then waits on the machine expected to finish first.
Nothing lets an operator or a caller keep a gate on this machine:
to run `septim-farm-trial`'s Neve side of a parity comparison, the run had to stop `lymfarm` on Septim over SSH.

## Operator decision (2026-12-02)

Every gate can be told where it runs, with `auto` as the default that places it where there is room and where it fits.
Septim is measured faster than Neve, so `auto` uses the farm when one is connected and has room.
Gates run from many places all the time, so placement stays automatic; the only override is forcing a gate local.
A forced `farm` is left out.

## Idea

- A per-gate key, such as `gate.gates.<key>.host: auto | local`, and a `--host` flag on `lym gate test` that overrides it for one call.
- `auto` is today's choice in `farmchoice.go`: the machine expected to finish first.
- `local` never asks the farm.
