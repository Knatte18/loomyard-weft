---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code round 2

## Changes

- F1 (commit f30eda1c7): `readBeamSetting` in `internal/hubgeom/beammodes.go` passes `configengine.KeyName(dobbyengine.ConfigSpec().Name, key)` as the warning's `key` attribute, so it logs `beam.<key>`. The message text and the error attribute are unchanged.

No test was added: the finding is no coverage gap, and no test asserted the bare name.
`lym gate test ./internal/hubgeom` passed, at the default tier and with `--tier 1`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
