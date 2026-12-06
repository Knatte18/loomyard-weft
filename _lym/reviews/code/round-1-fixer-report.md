---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (commits 218dbd2f1, e9ea817fc): `docs/gate-farm.md` and the long help in `internal/gatecli/pair.go` name a reboot and a closed `lymfarm SSH` window as times to run the script again.
  The review's `pair.go:128` is the long help at line 87.
  The self-check found the same stale "once" in the printed instruction (`pair.go`, with its assertion in `pair_integration_linux_test.go`) and in the comments of `farmdoc.go` and `lymdirs/dirs.go`; all now agree.
- F2: `_lym/landing/summary.md` `## Tests` names the `TestFarmPair` change; `lym loom validate-description` passes. The file lies under `_lym`, so it is edited but not committed.
- F3 (commit bca556716): `farmSetupTitle` comment replaced as proposed.
- `go vet` passes on `internal/gatecli` and `internal/lymdirs`; `lym loom lint-comments` passes.
- Not red-checked: the changed assertion in `pair_integration_linux_test.go:555` was not run through `lym gate test`; it only drops the word "once" from the expected substring, and the printed text changed in step.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, stale "once" in `pair.go:282`, `farmdoc.go:28`, `dirs.go:290` — fixed as proposed; NIT `docs/gate-farm.md:77` — premise false, it describes a second hub's pairing and not when to re-run; NIT overlap of `pair.go` lines 87 and 90 — no change, no contradiction.
- fix-affected-set: LOW, same "once" sites — merged with the above, fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
