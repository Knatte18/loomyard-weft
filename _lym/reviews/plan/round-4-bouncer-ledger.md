---
round: 4
ledger:
    - key: approval-not-bound-to-shown-offer
      rounds:
        - 1
      status: resolved
    - key: package-added-after-approval-never-recorded
      rounds:
        - 1
        - 2
      status: resolved
    - key: held-link-never-exchanges-again
      rounds:
        - 1
      status: resolved
    - key: token-offer-carries-no-hubs
      rounds:
        - 1
      status: resolved
    - key: own-user-offer-row-needs-real-sshd
      rounds:
        - 1
      status: resolved
    - key: hubs-subset-pending-offer-recurs
      rounds:
        - 1
        - 2
      status: resolved
    - key: hello-name-unbound-and-lock-files-leak
      rounds:
        - 1
      status: resolved
    - key: open-link-survives-revoke
      rounds:
        - 1
      status: resolved
    - key: pair-can-hold-two-links
      rounds:
        - 1
      status: resolved
    - key: test-flags-bound-leaves-real-reads
      rounds:
        - 1
      status: resolved
    - key: approve-pending-skips-link-line-and-note
      rounds:
        - 1
      status: resolved
    - key: package-names-unchecked-from-store-and-record
      rounds:
        - 1
      status: resolved
    - key: testhost-builds-host-without-hubfacts
      rounds:
        - 1
      status: resolved
    - key: trust-way-forwards-still-prerequisite
      rounds:
        - 1
      status: resolved
    - key: card6-search-misses-farmdoc
      rounds:
        - 1
      status: resolved
    - key: two-tier-test-packages-name-no-files
      rounds:
        - 1
      status: resolved
    - key: card5-test-calls-later-card-needsapproval
      rounds:
        - 2
      status: resolved
    - key: card2-test-needs-card5-package-recording
      rounds:
        - 2
      status: resolved
    - key: release-key-made-after-approval-never-offered
      rounds:
        - 2
      status: resolved
    - key: link-resends-whole-release-every-recheck
      rounds:
        - 2
      status: resolved
    - key: release-link-tier1-test-cannot-connect-or-finish
      rounds:
        - 2
      status: resolved
    - key: test-flags-unbounded-off-loopback
      rounds:
        - 2
      status: resolved
    - key: card9-edits-nonexistent-farmserve-test-ref
      rounds:
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: card9-inwsl-misses-kernel-release
      rounds:
        - 4
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: card12-lacking-root-steps-not-via-helper
      rounds:
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: card6-omits-farminstallcommand
      rounds:
        - 4
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: lacking-lines-promise-installs-offer-never-carries
      rounds:
        - 4
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: card12-hardcodes-ly-orch-address
      rounds:
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Rounds 1 to 3 raised and resolved 22 keys; round 3 found nothing. Round 4 is the incremental round over the ahead-align amendments and raised six new BLOCKING findings, F25 to F30, on cards 6, 9 and 12. Five are mechanical corrections with fix text given. F29 is a decision between keeping the direct apt-get command for packages outside `gate.farm.packages` and carrying toolchain libraries in the offer, and it needs a parent ruling.
