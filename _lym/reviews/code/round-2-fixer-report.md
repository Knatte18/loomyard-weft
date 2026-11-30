---
dispositions:
  - id: F8
    disposition: fixed
---

# Fixer report, round 2

## Changes

- F8, commit `2b7b6b6be`:
  `internal/reedengine/config.go` declares the exported `PaneMemoryMaxKey` and keys the `Categories` entry with it.
  `internal/gatecli/keynames.go` drops `reedModule` and `paneMemoryMaxKey`.
  `carriedCapKillLine` in `internal/gatecli/tierrun.go` names the key through `reedengine.ConfigSpec().Name` and `reedengine.PaneMemoryMaxKey`.
  The rendered line is unchanged.
  The rest of the `config.go` diff is gofmt realignment of the `Categories` map.

Verification: `lym gate test --tier 1 ./internal/gatecli ./internal/reedengine` exited 0 with 611 discovered, 289 passed, 0 failed and 322 skipped.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
