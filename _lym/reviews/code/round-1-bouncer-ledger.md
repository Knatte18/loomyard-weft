---
round: 1
ledger:
  - key: codex-read-only-launch-lacks-write-deny
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: refused-answer-relay-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: instructions-branch-on-orch-own-level
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: role-autonomy-rules-dropped
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: answerer-restart-and-run-left-settle-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: second-answerer-orphans-first
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hand-on-retry-forwards-twice
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: read-only-redirect-both-streams-passes
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: nil-shuttle-seam-panics-on-settle
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: role-slack-names-a-level
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: build-settings-doc-hook-order-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The weightiest findings concern the new cold answerer:
its read-only launch on Codex can still write files, and an answer creel refuses is lost.
The rest cover instructions left over from the removed level rules, the change description, test coverage
and smaller defects in the answerer's settle paths and the read-only shell row.
