---
round: 1
ledger:
  - key: archive-tag-raw-push-before-rerun
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: leftover-task-branch-omits-cleanup-verb
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: orch-role-forbids-prime-code-push
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-bullet-module-coverage
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: refusal-spec-contradicts-raw-push-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unlanded-branch-delete-command-undelimited
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised six findings, all open.

- Two texts name a raw push or delete where a lym verb does the step: the archive tag way forward and the leftover task branch refusal.
- The orch role text conflicts with the new step that sends the prime's code push to the orch.
  This is the one gating finding, and its fix changes the role contract.
- The pattern bullet and the refusal spec need to match the new owner clause.
- One command lacks delimiters.

The review reports that the `internal/fabricengine` tests were not run.
It also leaves two points unverified: that the `lym fabric remove` re-run reaches the archive tag in every case, and whether a test pins the wording or size of the orch role text.
