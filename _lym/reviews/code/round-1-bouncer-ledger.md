---
round: 1
ledger:
    - key: cleanup-origin-only-keep-rules-untested
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: cleanup-remote-warp-unlanded-read-untested
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: adopt-remote-no-origin-fork-rows-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: remove-pushes-off-teardown-row-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: anchor-child-fork-across-parent-move-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: clone-empty-seam-warning-drop-unnamed
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: df347ad19-remaining-call-sites-unreported
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: research-outcome-closes-fabriccli-share
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-to-check-pairteardown-claim-wrong
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: second-clone-teardown-registered-after-fatals
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: sync-step-not-gated-on-locked-pair
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 opened all eleven findings.
The main theme is that folding the `internal/fabriccli` integration tests into flows dropped assertions whose rules no lower test holds: cleanup keep rules and the unlanded read (both BLOCKING), no-origin forks, the pushes-off teardown, a child across its parent's anchor move, and the healthy clone's empty `seam_warning`.
The change description (`_lym/landing/summary.md`) also gives wrong or missing accounts of some drops and of the `df347ad19` check, and the research doc overstates what the change closed.
Two small test-robustness points complete the set.
