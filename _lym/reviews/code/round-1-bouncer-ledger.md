---
round: 1
ledger:
    - key: preset-bare-all-targets-key-name
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: preset-push-failure-stops-and-misreports
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: preset-farm-keys-omitted-without-ruling
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: python-guide-intro-omits-lenses-yaml
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: preset-top-level-quoted-scalar-loses-quoting
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, with five findings, all open.

- The preset verb's help text and `docs/languages.md` name `all_targets` without its full key path (F1).
- `applyPreset` treats a failed push after a landed commit as an uncommitted write and stops there (F2).
- The presets set no farm key, and no ruling records that narrowing; the run's parent decides it (F3).
- The python guide's intro leaves out `lenses.yaml` (F4).
- A top-level quoted scalar in a preset loses its quoting (F5).
