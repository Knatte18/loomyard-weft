---
round: 1
ledger:
    - key: owner-archive-shared-copy-masks-beam-only-rule
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: research-preamble-and-index-not-updated
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: per-package-git-listing-absent
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: summary-dobby-pair-count-misstated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-beamcli-figure-timing-claim
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: dobby-merged-test-doc-comment-and-file-name
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: queue-hub-comment-enumerates-consumers
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: redundant-runs-fixture-wrapper
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: pairteardown-fixture-comments-misdescribe
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 reviewed a diff that changes only test files in `internal/loomcli`, `internal/pairteardown` and `internal/beamcli`.
The main defect is a test fold that runs two archives over one hub copy, so the second can no longer show which pairs it tagged.
The other blocking item is the research study the change acts on, which was not updated.
One item waits on a choice: whether the goal's per-package git process listing is a deliverable.
The rest are comment, naming, change-description and test-helper corrections.
