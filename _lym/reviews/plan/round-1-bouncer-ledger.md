---
round: 1
ledger:
  - key: ratcheted-files-grow-no-move
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: deps-notice-labelled-landing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: run-post-receiver-geometry-failure
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: relay-drop-rests-on-missing-refusals
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: design-wrong
  - key: awaitsreply-openquestions-comments-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: holder-settled-notice-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gateholddeps-doc-old-destination
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: untagged-post-comments-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: direct-line-double-route-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: extends-on-rewritten-list
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: creel-notice-step2-noop
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eleven findings.
The gating ones are the ratcheted files that cards 3, 4, 6 and 10 grow with no move or cut, and `RunPostReceiver`, whose geometry read failures are unspecified against the rule that a broken module never blocks a run's post.
Card 10's `Deps.Notice` wrap labels every notice a landing, which is a consistency MEDIUM.
The rest are stale comments, an Extends typing error, an unstated Direct-line route and a no-op branch in Tick step 1.
