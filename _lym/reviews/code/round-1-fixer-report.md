---
dispositions:
  - id: F1
    disposition: fixed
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
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1 (`70023d8ca`): removed the `RunScratchDir` comment line in `internal/loomcli/wiring.go`; the file is back at 1663 lines, its ratchet entry.
  `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes.
- F2 (`3146ceb0b`): `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` now name every template key but `upkeep`, plus `darn-guards`.
- F3 (`a0b1f365c`): `pattern/PATTERN-test-speed.md` gains the `darn-guards` row, the rewritten marker bullet and the bullet on the two tests.
  The review's unverified question, whether a background edit must be declared first, is left to the parent.
- F4 (`24ef82810`): `guardsNoteFormat` tells the fixer to run the guard call first and then the row's own gate call; doc comment updated.
- F5 (`732bd8005`): `pattern/PATTERN-gate-slot.md` lists the Darn-Write guard pass as a verify site.
- F6, F10: `_lym/landing/summary.md` Markers bullet rewritten and the blast radius set to `gate`.
  `lym loom validate-description` answers ok.
  The file is under `_lym`, so it is not committed.
- F7 (`6beac4904`): `guarded` counts the guard fixers one call spawns and stops at attempts plus one; `WrapRowGate` doc says so.
  No test row added: the review marked it optional and `fakeFixer` was not read for an interrupted end.
- F8 (`b68315939`, `a8ed8498c`): `resolveGuardsGate` warns and returns no guard pass when the key's call cannot be read; doc updated.
  `internal/logger` is added to the `internal/shedrecipe` import allowlist with a reason, since `TestToldGeometryInvariant_AllowlistOnly` failed without it.
  New row `AnUnreadableGuardsKeyRunsNoGuardPass` in `TestGateFixerElement` (coverage gap named by a self-check fork).
  Red-checked: with `resolveGuardsGate` returning the error again, the row failed in `lym gate test --tier 0 ./internal/shedrecipe -- -run TestGateFixerElement`.
  The code is restored and `git diff` showed only the test change before commit.
- F9 (`dc87f7087`): `TestCrossCompileLinux` doc names `darn-guards`, split over two lines for the comment lint.

Gate: `lym gate test --tier 0` over `./internal/gatefixer ./internal/shedrecipe ./internal/loomcli ./internal/pattern ./cmd/lym` passed, failed 0.
`lym loom lint-comments` reports ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, F2 marker list is a closed list built from the template's keys, so a hub-declared key beyond the template is skipped: deferred.
- fix-proposal, LOW, F8 no test pins the no-pass-on-error behaviour: fixed, row added and red-checked as above.

## Disputed

None.

## Deferred

- Self-check finding on F2 (marker list covers only template keys).
  Reason: the marker is a fixed list, as the review's fix names it, and I could not read the hub's declared gate keys beyond `darn-guards` from this worktree.
  What closes it: the run's parent or the operator confirms from the prime which keys the hub's `gate.gates` declares beyond the template, and a decision on a marker form that does not list keys, if any hub key is missing.

## Rulings

None.
