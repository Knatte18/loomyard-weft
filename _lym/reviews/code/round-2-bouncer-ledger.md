---
round: 2
ledger:
  - key: held-round-hold-and-line-not-retried
    rounds: [1]
    status: resolved
  - key: release-cycle-drop-misses-project-members
    rounds: [1]
    status: resolved
  - key: release-setdeps-overwrites-concurrent-edges
    rounds: [1]
    status: resolved
  - key: release-edges-to-dropped-units
    rounds: [1]
    status: resolved
  - key: swept-notes-never-swept-again
    rounds: [1]
    status: resolved
  - key: board-policy-gives-orch-the-release
    rounds: [1]
    status: resolved
  - key: bundled-fixes-project-exception-dropped
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way
    rounds: [1]
    status: resolved
  - key: release-reread-and-refusal-drop-untested
    rounds: [1]
    status: resolved
  - key: release-reread-ignores-park
    rounds: [1]
    status: resolved
  - key: escalation-read-error-holds-run
    rounds: [1]
    status: resolved
  - key: triage-kind-stencil-darn-only
    rounds: [1]
    status: resolved
  - key: glossary-triage-agent-stale
    rounds: [1]
    status: resolved
  - key: wide-note-escalates-sweep-line
    rounds: [1]
    status: resolved
  - key: held-run-questions-settled-unanswered
    rounds: [1]
    status: resolved
  - key: settle-operator-hold-note-names-no-findings
    rounds: [1]
    status: resolved
  - key: triage-agent-template-doc-comment-stale
    rounds: [1]
    status: resolved
---

Round 1 raised its findings mainly against the autonomy module's release pass and held-round handling,
the dobby's sweep bookkeeping, and text that was stale about what lym now does itself.
Round 2 found all of them resolved but one.
The dropped bundled-fixes project exception stays open as a parent decision;
the review reports that ruling parent-d9d2cd accepts the drop, with no added entry in the decision record.
