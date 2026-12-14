---
round: 2
ledger:
    - key: release-down-not-in-lease-refusal
      rounds:
        - 1
      status: resolved
    - key: install-under-lock-skips-decide
      rounds:
        - 1
      status: resolved
    - key: container-check-unrunnable-on-neve
      rounds:
        - 1
      status: resolved
    - key: lymrelease-missing-testmain
      rounds:
        - 1
      status: resolved
    - key: release-down-lifecycle-lost-on-reconnect
      rounds:
        - 1
      status: resolved
    - key: release-chunk-handoff-loses-order
      rounds:
        - 1
      status: resolved
    - key: hubevents-doc-important-kinds-stale
      rounds:
        - 1
      status: resolved
    - key: endrole-kill-cuts-install
      rounds:
        - 1
      status: resolved
    - key: release-dir-step-skip-undefined
      rounds:
        - 1
      status: resolved
    - key: write-release-replace-leaves-mismatch
      rounds:
        - 1
      status: resolved
    - key: farmlisten-doc-drain-sentence-under-extends
      rounds:
        - 1
      status: resolved
    - key: cli-cobra-quarrycli-line-stale
      rounds:
        - 1
      status: resolved
    - key: overview-doc-not-updated
      rounds:
        - 1
      status: resolved
    - key: credential-dir-comments-omit-release-key
      rounds:
        - 1
      status: resolved
    - key: fetched-parts-not-checked-against-manifest
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: probe-seeds-hub-board
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: listener-test-fakes-release-probe
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: commit-body-never-reaches-change-description
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
## Cross-round record

Round 1 raised 14 findings (4 BLOCKING, 3 MEDIUM, 7 LOW), mostly on the refusal and install logic of cards 8 and 9.
Round 2 reports all of them resolved.
The container check on Neve was settled by the decision record's added entry "D2's container check runs off the run".

Round 2 raised 4 new BLOCKING findings:

- Card 8 installs fetched parts without comparing them with the signed manifest's digests.
- The probe (cards 6 and 8) runs an unaccepted binary in the hub's anchor worktree, where the root pre-run seeds the board.
- Card 9's tier0 test fakes the `lymrelease` probe.
- Card 11 routes the container command and image through a commit body the Describe session never reads.

Points the round-2 reviewer noted without raising them: plugin marker files against the tree hash (a choice for the parent, unverified for `ly`), a lease admitted during an install against D7, and an offer on a new connection dropped during an install.
