---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code review round 2

## Changes

Commit `cbce6a49d`, `lymnet: fix F1 — keep gaming mode's slot limit after a thread count is picked`.

- F1: `policyOf` states gaming mode's slot count whether or not a count was picked.
  `gamingHolds` and `cpusInForce` are unchanged, so a pick still overrides gaming mode's CPUs.
  The `--threads 0` row with `game.exe` running wants the pool 1.
  The comments, package docs, verb help, `docs/gate-farm.md` and the window's line now say that the slot limit stays.
  No test function was added.
- `_lym/landing/summary.md`, not committed here: its line on a picked count still said the slot limit is lifted, and is corrected.
  `lym loom validate-description` passes.

Red-checked, each with the old code or text put back:

- `TestPeerVerbs`, the gaming subtest: failed at the `--threads 0` row, with 4 slots where it wants 1.
- `TestTheFarmWindowsKeysChooseTheCountAndItsLinesShowTheShareReadBack`: failed at both assertions of the overridden line.

`lym gate test --guards` passed over `internal/peercli`, `lymnet/peerengine` and `lymnet/farmserve` before the commit.
Nothing of the Windows script was run.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, the change description states the old behaviour: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
