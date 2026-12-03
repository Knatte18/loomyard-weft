---
round: 1
ledger:
  - key: gate-key-without-comments-lint-silent
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: comments-base-not-merge-record-tip
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-should-be-one-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: template-yaml-lints-against-head-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: comment-base-computed-for-keys-without-comments-lint
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fork-fixer-told-time-budget
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stop-there-wording-halts-fixer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: time-budget-assertion-pins-stencil-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: writer-prompts-lack-lint-verb
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 is the first round; there is no earlier ledger.
Nine findings are open.
F1 (BLOCKING, scope) says a `--gate` key with no `comments` lint, such as `darn-write`, still prints nothing about comments.
F2 (MEDIUM, design) says the key's comments base is the local parent merge base rather than the merge record's tip.
F5 (LOW, design) says the base is computed for keys that never run the lint; it shares call sites with F1.
F3, F4, F6, F7 and F8 are wording, summary and test-string corrections.
F9 is a decision for the run's parent about whether findings-only delivery of the lint verb meets the board's ask.
