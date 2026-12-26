---
round: 1
ledger:
  - key: clone-first-config-write-by-dev-build
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: clone-new-hub-lacks-worktree-defaults
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: heddle-pages-rendered-by-dev-build
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: config-preset-and-reconcile-ungated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: deploy-checkout-stamp-link-and-quote
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stencil-sync-refusal-untested
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: creel-template-comment-omits-dev-grant
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-docs-omit-dev-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: the main paths hold, with one shared decision in `internal/sandboxhub` asked by the reconcile walk, the seeding and the four start verbs.
What is open is at the edges of the rule:

- The clone of a new hub outside the sandboxes: an exception awaiting the parent's ruling, and the incomplete hub that exception leaves (the second falls away if the clone is refused).
- Writers the rule does not reach: heddle set, remove and replay pages; `lym config preset`; `lym config reconcile --apply` without `--layer`.
- Four LOW items: the checkout stamp, a missing sync refusal test, a template comment and three package docs.
