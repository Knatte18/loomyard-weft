---
round: 1
ledger:
  - key: areaengine-rederives-lym-config-dir
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: tests-skip-by-design-and-child-body-is-test-func
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: hand-written-proc-fixtures-no-recording
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: area-reads-cgroup-before-filter-count
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: slack-geometry-needs-bolt-record-for-area-hubs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: deleted-scope-trim-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: areaoff-and-open-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: record-repository-write-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: inside-area-machine-entry-success-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-names-less-than-diff-breaks
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: scope-scan-fails-on-esrch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: readpeer-leaks-pidfd
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hubdirectory-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: testhubkey-tautological
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: startable-error-branches-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: makecreelsocketdir-modes-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: corrupt-legacy-record-row-missing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hubs-verb-area-listing-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-machine-record-wording-in-callers
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round; every finding is new and open.
The gating set is the three BLOCKING findings (config directory re-derivation, skips by design with a child-process test body, hand-written `/proc` fixtures) and the MEDIUM design findings on the cgroup read order, the Slack geometry of area hubs, and the untested trim, drop predicate and `Record` and `Startable` paths.
The blast-radius finding is MEDIUM but class `consistency`, so it does not gate by itself.
The hand-written fixtures and the Slack geometry split change a contract or an approach, so they are marked `design-wrong`; the rest are local corrections.
