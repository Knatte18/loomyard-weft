---
round: 1
ledger:
  - key: closed-budget-decision-stays-pending
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: arbiter-verb-route-files-no-deferred-note
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: budget-accept-open-with-partial-deferral
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unattended-bound-fails-open-on-unread-level
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: escalation-record-without-marks-reads-clean
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unrecorded-decision-class-exemption-in-unattended-accept
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way-over-changed-record
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: fix-review-open-findings-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-note-filer-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unattended-refusal-error-paths-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unreadable-earlier-decision-file-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: production-autonomy-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: live-gate-read-twice-per-escalation
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-note-filing-hand-back-omits-content
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fixer-report-freshness-by-modtime
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: orch-role-lists-budget-as-fault
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: recipe-spec-stale-on-budget-escalations
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: budget-detail-says-only-parent-may-accept
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: accept-help-omits-unattended-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The gating work centres on two bounds.
The budget bound on the arbiter's accept leaks through a closed decision left pending and through a partial deferral.
The unattended bound leaks through a failed level read and through escalation records that lack the input marks.
One further gating finding is missing test coverage on the read that guards an unattended Finalize accept.

The decision-class exemption in the unattended accept is the run parent's call; the review tells the fixer to leave that code in place and defer it.
