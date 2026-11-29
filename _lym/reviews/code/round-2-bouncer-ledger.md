---
round: 2
ledger:
  - key: closed-budget-decision-stays-pending
    rounds: [1]
    status: resolved
  - key: arbiter-verb-route-files-no-deferred-note
    rounds: [1]
    status: resolved
  - key: budget-accept-open-with-partial-deferral
    rounds: [1]
    status: resolved
  - key: unattended-bound-fails-open-on-unread-level
    rounds: [1]
    status: resolved
  - key: escalation-record-without-marks-reads-clean
    rounds: [1]
    status: resolved
  - key: unrecorded-decision-class-exemption-in-unattended-accept
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way-over-changed-record
    rounds: [1]
    status: resolved
  - key: fix-review-open-findings-untested
    rounds: [1]
    status: resolved
  - key: merge-danger-blast-radius-understated
    rounds: [1]
    status: resolved
  - key: board-note-filer-untested
    rounds: [1]
    status: resolved
  - key: unattended-refusal-error-paths-untested
    rounds: [1]
    status: resolved
  - key: unreadable-earlier-decision-file-untested
    rounds: [1]
    status: resolved
  - key: production-autonomy-wiring-untested
    rounds: [1]
    status: resolved
  - key: live-gate-read-twice-per-escalation
    rounds: [1]
    status: resolved
  - key: failed-note-filing-hand-back-omits-content
    rounds: [1]
    status: resolved
  - key: fixer-report-freshness-by-modtime
    rounds: [1]
    status: resolved
  - key: orch-role-lists-budget-as-fault
    rounds: [1]
    status: resolved
  - key: recipe-spec-stale-on-budget-escalations
    rounds: [1]
    status: resolved
  - key: budget-detail-says-only-parent-may-accept
    rounds: [1]
    status: resolved
  - key: accept-help-omits-unattended-refusal
    rounds: [1]
    status: resolved
---

Round 2 resolves every round 1 key but one.
The budget bound on the arbiter's accept and the fail-closed reads of the autonomy level and the escalation record now hold, as the fresh review reads them.

The one open item is the unattended accept's exemption for BLOCKING entries of class decision.
Round 1 filed it for the parent to rule; the review reports the ruling as in scope, and the code, tests, help text and change description still carry the exemption.
