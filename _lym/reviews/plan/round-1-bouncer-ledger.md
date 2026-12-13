---
round: 1
ledger:
  - key: gitshim-verb-runs-root-stencil-seed
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: shim-own-git-reads-bypass-gitexec
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: reset-floor-not-reread-under-locks
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: stage-update-duplicates-unlisted-stage
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: real-git-resolution-replaces-wrapper-program
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: non-orchestrator-prime-strand-misses-git-prime-rule
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: shim-unlisted-git-global-options
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: gitrepo-public-methods-bundled-in-fabricengine-card
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: docs-overview-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-stopreflogs-read-only-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rebase-way-forward-shadowed-by-head-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: non-commit-target-named-input-unreachable
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: git-facts-open-host-git-before-caller-scope
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
---

Round 1 raised 13 findings: 2 BLOCKING, 6 MEDIUM and 5 LOW.
All are open, since no fix has been reviewed yet.

The blocking pair sits in the card that runs the git shim: the verb lacks the annotation that skips the root pre-run's stencil seed, and the shim's own git reads run raw outside the PATTERN exception.

The rest cluster in the host-side git operation (floor read timing, duplicated stage sequence, card granularity), the broker rules (prime callers, rebase message, an unreachable refusal input), the daemon (reflog claim, facts opened before scoping), the real-git resolution under a wrapped run, the shim's global-option reading and `docs/overview.md`.

Three open findings carry `design-wrong` fixes: the shim's read path, the floor reader on the ref-moving reset and the order of caller scoping against the host-git open.
