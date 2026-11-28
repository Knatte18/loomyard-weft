---
round: 1
ledger:
  - key: brief-file-ban-narrowed-to-target
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: brief-worktree-add-origin-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: brief-omits-unresolved-remote-push-trigger
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: revert-way-forward-misses-commits-and-refs
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untouched-push-way-forward-overclaims
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: scp-destination-named-as-remote
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: first-counted-invocation-rule-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-overstates-way-forward-coverage
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: mutating-command-docs-say-outside-created
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-lead-contradicts-allowance
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-constant-docs-say-fix-round-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened every key.
The findings fall in three groups: what the two fork briefs allow compared with what the fork audit counts,
the wording and rule naming of the audit's halt message, and docs and tests that lag the new behaviour.
The one gating key is `brief-file-ban-narrowed-to-target`.
