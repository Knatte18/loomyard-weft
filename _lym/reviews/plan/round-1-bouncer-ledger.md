---
round: 1
ledger:
  - key: file-length-ratchet-not-targeted
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: intake-owed-line-never-clears
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: level-branch-scan-misses-forms
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: dobby-loop-go-line-cap-headroom
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: beammodes-failed-read-literal-missing-triage-cells
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: slack-hook-help-says-autonomy-on
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: severe-go-header-says-autonomy-on
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: intake-test-subtests-misdescribed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unknown-level-fallback-unreachable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

First round, so every entry is new and open.

The weight sits on card 8 (beam triage): the owed-line flag rule, the room left in `dobbyengine/loop.go`,
its share of the file-length ratchet, and its account of the intake test it deletes.
Card 4 shares the ratchet defect and leaves the Slack hook text naming the retired level.
Card 9's scan matches fewer branch forms than the declared `PATTERN-autonomy-table` entry asks it to hold.
The rest are local corrections on cards 1, 5 and 6.

The reviewer left several claims untraced: card 6's config-layer claims, card 7's marker fill and stencil test,
the D2 migration's mail assertion, most of card 8's deleted or narrowed tests, and card 9's scan cost.
