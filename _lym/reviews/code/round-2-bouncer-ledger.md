---
round: 2
ledger:
  - key: snapshotreader-branchexists-unreachable
    rounds: [1]
    status: resolved
  - key: moved-verbs-private-handles-outside-reader
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: discard-task-branch-no-real-repo-test
    rounds: [1]
    status: resolved
  - key: takeover-landing-retry-untested
    rounds: [1]
    status: resolved
  - key: localconfig-nonfiles-refstorage
    rounds: [1]
    status: resolved
  - key: readfields-nested-join
    rounds: [1]
    status: resolved
  - key: localconfig-repeated-blocks
    rounds: [1]
    status: resolved
  - key: doc-lock-test-sentence-stale
    rounds: [1]
    status: resolved
  - key: summary-localconfig-callers-narrowed
    rounds: [1]
    status: resolved
  - key: localconfig-empty-last-key-part
    rounds: [1]
    status: resolved
---

Round 1 raised ten findings.
Round 2 resolved nine: the BLOCKING `branchExists` reachability gap, both missing real-repository tests, and the LocalConfig, join and wording findings.
The repeated-blocks finding was withdrawn after a rebuttal and is recorded as resolved.
One remains open: round 2's F1 carries the scope finding on moved verbs that still open their own handles, MEDIUM and not gating by class.
