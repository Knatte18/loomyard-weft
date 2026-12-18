---
round: 1
ledger:
  - key: intake-timer-replaces-unconcluded-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: triage-lines-routed-to-ancestor-orch
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: worktree-level-refusal-quotes-release-ask
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: intake-role-text-names-only-dobby-line
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: beamcli-doc-dobby-starts-triage-agent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: waiting-issues-unnamed-on-failed-intake-start
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: rehanded-tidy-report-mailed-as-skipped
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: intake-template-header-names-dobby-starter
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened all eight keys. They come from moving the intake and triage work from the dobby to the autonomy module:

- Behaviour the removed dobby code had: the guard on a standing intake record, the proposal wording on a worktree-level refusal, and the waiting line on a failed start.
- Routing: handed lines now go to the nearest live orch, which is a choice for the parent.
- Re-handed work: a tidy report handed again after its memory is gone.
- Text left behind: the intake role file, the beamcli package doc and the intake template header.
