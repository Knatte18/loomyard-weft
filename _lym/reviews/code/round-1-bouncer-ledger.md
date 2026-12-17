---
round: 1
ledger:
  - key: long-option-removal-swallows-valueless-switch
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: flagged-way-forward-replaces-whole-step
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: mixed-command-rewritten-in-part
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refusal-claim-overstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: root-cause-misreads-deleted-migration
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: registration-test-third-copy
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: six findings, none BLOCKING, two MEDIUM, four LOW.
The review reports that the reinterpretation handles the trial's command, runs once behind its marker and mails the orch, with the run-time refusal unchanged.

The open points:

- The long-option pattern removes `--name {skip_file}` for any name, so a valueless switch before a positional placeholder is lost and not flagged.
- The flagged line's `--set` advice replaces the whole step.
- A command with both a removable and an unremovable use is changed and flagged, while the goal asks that it be left as it is.
- The flagged line, the function doc and the change description overstate which drift runs are refused.
- The change description and Root-Cause trailer misstate what the deleted migration removed.
- The drift registration test repeats the orch and loom ones.
