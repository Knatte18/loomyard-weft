---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F2: `_lym/landing/summary.md` names the blast radius `agents`; `lym loom validate-description` accepts it.
- F3, F7 (commit `712c0c415`): in `internal/rewriteengine/rate.go`, the errors of `ReadMeasurements` and `StorePeak` name the measurements file,
  and the doc comment of `MeasuredRate` no longer names `DefaultRate`.
- F4 (commit `c722f123e`): `contracts/stencils/shed/shed-template-driver.md` has the driver wait for the job's own exit as its shell tool reports it.
  On the point the finding left unverified:
  I read no text that states how a Codex session's shell tool reports the exit of a background job.
  `contracts/stencils/engine/codex/background-command.md` has a Codex session run a long `lym` command in the foreground.
  The new sentence makes no claim about either engine.
- F5 (commit `d57d8e07e`): `divideCommand` in `internal/rewritecli/cli.go` refuses a `--rate` that is NaN or infinite.
- F6 (commit `8209c9240`): the package-tree line in `docs/overview.md` names the measurements and the rate.
- From the self-check: `_lym/landing/summary.md` says that the shed driver's prompt changed.

No test was added or changed.
`lym gate test --guards` passed for each commit, and the tier 1 tests of `internal/rewritecli` passed after F5.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description does not say the shed driver's prompt changed: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
