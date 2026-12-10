---
round: 1
ledger:
  - key: d6-fold-setenv-serial-steps
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-serial-bound-no-measurement
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d4-queue-test-count-sixteen-vs-fourteen
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d2-landing-behind-origin-no-kept-step
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d11-tasks-1-2-no-call-for-6s-bound
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d7-stencil-cache-scope-too-broad
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d1-overlap-rule-source-and-other-hubs
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d6-fold-cuts-no-step-vs-loomcore-moves
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: d4-failed-entry-removal-lost
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
---

Round 1 is the first round; there is no prior ledger to carry forward.

Two gating design findings stay open at MEDIUM: D6's per-family fold leaves the `t.Setenv` serial steps to Plan (F1), and D2's critical effect kind "a landing pushed behind origin" has no named kept step in D4 or D5 (F4).
Four consistency findings at MEDIUM are local corrections whose text the review already spells out: the missing measurement and criterion for D6's 1 s serial bound (F2), the sixteen-versus-fourteen count of queue and index-row tests in D4 (F3), how tasks 1 and 2 hold D1's 6 s bound without task 3's package calls (F5), and D7's stencil-cache rule narrowed to tier1 and tier2 hubs (F6).
Three LOW findings remain: D1's overlap rule names no record source and misses other hubs (F7), D6's "the fold cuts no step" contradicts its moves to internal/loomcore and D3's trigger (F8), and D4 drops the failed entry removal step that guards queue state (F9).
