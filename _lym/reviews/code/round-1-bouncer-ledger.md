---
round: 1
ledger:
    - key: triage-write-list-restates-rules
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: single-triage-instruction-unrecorded
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: recurring-filing-drops-motif-reason
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: relabel-bypasses-motif-reason
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-agent-refusal-offers-denied-write
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: start-refusals-offer-refused-upsert
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: shared-section-gives-triage-agent-refused-writes
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: intake-agent-can-set-motif-reason
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: run-agent-can-clear-motif-reason
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: readonly-allowlist-lacks-entry-types
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: overview-and-dobby-doc-old-triage-rules
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: skill-and-profiles-help-restate-rules
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pattern-background-lacks-new-carrier
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: scopechanged-comment-lacks-motifreason
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with 14 findings, all open.

The gating set is the triage write list (BLOCKING) and four MEDIUM design findings: the recurring filing, the relabel bypass, the run-agent refusal and the start refusals.
The common thread is that the new `motif_reason` refusal and the new rule set have not reached every writer, message and text that depends on them.

The single triage instruction is a decision for the run's parent, `ly:orch`: keep it, its verb and its `PATTERN.md` rule by a ruling, or take them out of the change.
