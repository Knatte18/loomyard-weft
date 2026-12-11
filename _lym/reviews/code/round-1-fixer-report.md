---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `bfc609234`: `wantLocalDenied["shuttle"]` in `internal/configreg/configreg_test.go` now includes `tenting`.
  `lym gate test ./internal/configreg` passed (tier0, 227 of 227).
  Red check: `TestModules_EveryTemplateKeyClassified`, with `tenting` set to `CategoryNone` in `internal/shuttleengine/config.go`,
  failed in `shuttle` with `LocalDenied = [deny_python run_dir]; want [deny_python run_dir tenting]`.
  The break is restored, and `git diff` was empty afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
