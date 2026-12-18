---
round: 2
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
      class: design
      severity: BLOCKING
      fix: mechanical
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
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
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
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: card2-test-needs-card5-package-recording
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: release-key-made-after-approval-never-offered
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: link-resends-whole-release-every-recheck
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: release-link-tier1-test-cannot-connect-or-finish
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: test-flags-unbounded-off-loopback
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 16 findings; round 2 resolved 14 of them. Two persist: the package added after approval (F17 carries F2), where card 6's way forward drops hubs off discovery, and the hubs subset that leaves a hub unanswered (F18 carries F6), where `Declined` is recorded only on the pending path.

Round 2 added six new BLOCKING design findings: card 5's test calls card 8's `needsApproval` (F19), card 2's test needs card 5's package recording (F20), a release key made after approval is never offered for pinning (F21), the link resends a whole release every recheck (F22), card 10's tier1 test cannot connect or finish in budget (F23), and the test flags are unbounded beyond loopback (F24).
