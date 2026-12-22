---
round: 1
ledger:
  - key: overlap-chaining-rule-widened
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: skill-pointer-misses-moved-rules
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: skill-handle-rule-false-for-upsert-merge
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: set-deps-help-wrong-for-user-note
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-omits-unrun-filelength-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: p0-row-meaning-dropped
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: summary-removed-rules-list-gaps
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: triage-spec-rule-above-dangling
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: widened-spec-descriptions-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: labels-help-omits-user-type
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new.
The review finds the change does what the entry asks, with gaps in three areas:
statements in the skill and `--help` that the code contradicts (handle rule, `set-deps` wait on a note, built-in types),
rules widened, unreachable or dangling after the move (overlap chaining, skill pointer, `P0` row, triage spec, spec descriptions),
and a change description that leaves out an unrun test and some removed rules.
