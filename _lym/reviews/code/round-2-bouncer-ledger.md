---
round: 2
ledger:
  - key: gate-key-without-comments-lint-silent
    rounds: [1]
    status: resolved
  - key: comments-base-not-merge-record-tip
    rounds: [1]
    status: resolved
  - key: merge-danger-door-should-be-one-way
    rounds: [1]
    status: resolved
  - key: template-yaml-lints-against-head-stale
    rounds: [1]
    status: resolved
  - key: comment-base-computed-for-keys-without-comments-lint
    rounds: [1]
    status: resolved
  - key: fork-fixer-told-time-budget
    rounds: [1]
    status: resolved
  - key: stop-there-wording-halts-fixer
    rounds: [1]
    status: resolved
  - key: time-budget-assertion-pins-stencil-prose
    rounds: [1]
    status: resolved
  - key: writer-prompts-lack-lint-verb
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings; round 2's review resolves eight of them (its F1 to F8).
The ninth, the writer stencils not naming `lym loom lint-comments` with the gate's base, remains open as a LOW `scope` finding.
The parent ruled it in scope, and the fix text already names the stencils and the line to add.
