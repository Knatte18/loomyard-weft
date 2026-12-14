---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Ran the farm run and replaced the estimate with its outcome, but left the log path and machine name out of the change description, since its body lands as the commit message and the log is an untracked file on one machine. No -p=1 was added: the run passed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: ran `lym gate test ./cmd/lym --tier 1 --host farm` at `5d1c6de1e`.
  It ran on `farm:septim` with `GOFLAGS=-trimpath -p=16 -timeout=20m -parallel=12`: 524 passed, 0 failed, 0 skipped, no memory kill.
  Log: `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261214T153031Z-tier1-4027707.log`.
  The log records no memory peak, and the run does not show how many links `go build ./...` ran at once.
  `_lym/landing/summary.md` states the outcome in place of the estimate.
- F2 (`5d1c6de1e`): reworded the comment at `cmd/lym/crosscompile_test.go:53`.
  Gate: `lym gate test --guards ./cmd/lym`, green.
- F3 (`c3d27dee8`): an empty commit carrying the `Root-Cause:` trailer.
- F4: added the bullet on the three tests that run no linker to `_lym/landing/summary.md`.

No test was added or changed, so there was nothing to red-check.
`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, the log path and machine name in the change description: fixed (both removed; this is why F1 is `fixed-differently`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
