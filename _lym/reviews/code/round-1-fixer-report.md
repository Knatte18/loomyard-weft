---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit `04bcb4a81`): `internal/gatecli/closing.go` `failedRunLabel`'s restore case no longer says `so it was not rerun`.
- F2 (commit `04bcb4a81`): `runEnd` gains `restoreOnFarm`, set in `report` from `record.Host != ""`.
  `failedRunLabel` appends the `--host local` way forward only when it is set.
- Self-check fix (commit `68578f93f`): `TestFailedRunLabel` gains the `NuGetRestoreErrorOnThisMachine` row.
- `_lym/landing/summary.md`: the quoted closing label, its farm-only part and the test rows match the code.
  `lym loom validate-description` passes.

Verification: `lym gate test ./internal/gatecli` passed on the committed code.

Red checks, each run with `-run TestFailedRunLabel -v` and restored afterwards, leaving `git diff` empty:

- `TestFailedRunLabel/NuGetRestoreError`: failed with the `restoreOnFarm` condition inverted, the label lacking the `--host local` part.
- `TestFailedRunLabel/NuGetRestoreErrorOnThisMachine`: failed with the condition replaced by `true`, the label carrying the `--host local` part.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set, LOW (no test holds the local-run wording of the restore label): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
