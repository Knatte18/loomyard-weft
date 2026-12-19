---
round: 1
ledger:
    - key: area-report-preamble-outcome-lags-index
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: midrun-lym-reinstall-unnamed
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: tenter-start-count-covers-checks-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 reviewed a documentation-only diff and raised three consistency findings.

- F1, `area-report-preamble-outcome-lags-index`: the preamble outcome in `docs/research/area-trial-sandboxes-round-3.md` lacks the third rerun that its index entry names.
- F2, `midrun-lym-reinstall-unnamed`: the new report's Setup does not say that the installed `lym` was replaced during the run.
- F3, `tenter-start-count-covers-checks-only`: the report calls 34 checks of a tenter start "tenter starts".

Each finding's text fixes the wording of its correction.
