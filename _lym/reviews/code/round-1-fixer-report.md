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
---

## Changes

- F2: `_lym/landing/summary.md`, Design decisions.
  The claim that a dropped window binds nothing like a reset window is replaced by what `forecast.go` does.
  Premise checked in `fallbackCapHolds`, `refusalUntil` and `fitRefusal`.
- F3 (991457e69): `docs/reference/claude-accounts.md` states the absent-window rule as `doc.go` does.
- F4 (d6cbf7b19): the `date`, `turnhook` and `lym` stubs in `hookcmd_integration_test.go` are written with `writeExecutable`.
  The self-check found one more site, fixed in 54a1aa35a: the `lym` stand-in in `statusline_integration_test.go`.
  These change test setup only, no assertion.
- F5: `_lym/landing/summary.md`, Tests, names the `writeExecutable` change and why.
  It names no gate failure, since I read no record of one.
- F6 (3ec9cf5b2): `TestMergeUsage` row `AStoredWindowWhoseResetIsTheReadTimeIsDropped`.
  Red-checked: with `>=` in `mergeUsage` the row failed; the comparison is restored.

`lym loom validate-description` and `lym loom lint-comments` pass after the last edit.
The `_lym` edits are uncommitted.

The gate runs after the F3 fix used `--host local`, after the farm refused tier1:
the farm on septim runs a different lym build than this hub and takes no run of it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (`statusline_integration_test.go` stub left on `os.WriteFile`): fixed as proposed.
- fix-proposal, LOW (the same site): merged with the finding above, fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
