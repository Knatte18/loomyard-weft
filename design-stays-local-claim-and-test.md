# The --host farm stays-local notice: claim matches code, line tested

`stays-local-claim-and-test` · Task · bug, gate, farm · running · Code-Burler-Review

## Seen (2026-12-03, landing of farm-host-silent-local)

The run's Code-Review ended on an accepted circling decision with two MEDIUM findings open:

- `gate-host-farm-claim-wider-than-code`: the text on `--host farm` claims more than the code does.
- `stays-local-line-untested`: the line printed when a tier stays local has no test.

Its landing also asks to check the `doc.go` sentence on `beam.gate_host` against `asksForFarm` and `runGreenAware` in `internal/gatecli`.

## Idea

Bring the claim and the `doc.go` sentence in line with `asksForFarm` and `runGreenAware`, and add a test for the stays-local line.
