---
round: 1
ledger:
  - key: host-merge-records-writes-follow-symlinks
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: host-reset-unconfined-git-and-file-opens
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: reset-records-push-pushes-head-branch
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: design-wrong
  - key: tenterkit-breaks-testkit-import-rule
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: wrapped-run-skips-tenter-freeze
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: gated-start-joins-other-step-or-batch
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: recorded-merge-gone-host-answers-missing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: host-read-heads-stale-own-tip
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merged-field-has-no-producer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: shared-decisions-depart-from-record
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: card-11-missing-after-card-5
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: cards-7-10-pattern-md-unordered
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: role-benches-tented-fabric-add
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: stage-pathspecs-not-literal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: empty-tenter-refusal-unreachable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: host-conclude-message-source-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: admitted-verbs-write-free-search-unnamed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
---

Round 1 is the first round, so every key is new.

The heaviest group is the host-side runs' reach.
The merge run's records-side writes and the webster reset's git children and file opens are not confined as D7 requires, and the reset's records push takes its code branch from HEAD, against D10.
The two file and child findings are both enumeration gaps: a card covers one or two sites of a kind the host run reaches many times.

Two BLOCKING findings cite PATTERN entries: the new testkit kit's imports, and the wrapped host child that runs outside the tenter freeze.
The freeze finding and the departures from D7 in the Shared Decisions both need the parent's ruling.

The rest concern card 8's host reads and commit message, the live-run join for the new gated kinds, card ordering, a field with no producer, one doc left stale and smaller points in cards 3, 5 and 14.
