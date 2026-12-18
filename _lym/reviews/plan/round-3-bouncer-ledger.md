---
round: 3
ledger:
  - key: approval-not-bound-to-shown-offer
    rounds: [1]
    status: resolved
  - key: package-added-after-approval-never-recorded
    rounds: [1, 2]
    status: resolved
  - key: held-link-never-exchanges-again
    rounds: [1]
    status: resolved
  - key: token-offer-carries-no-hubs
    rounds: [1]
    status: resolved
  - key: own-user-offer-row-needs-real-sshd
    rounds: [1]
    status: resolved
  - key: hubs-subset-pending-offer-recurs
    rounds: [1, 2]
    status: resolved
  - key: hello-name-unbound-and-lock-files-leak
    rounds: [1]
    status: resolved
  - key: open-link-survives-revoke
    rounds: [1]
    status: resolved
  - key: pair-can-hold-two-links
    rounds: [1]
    status: resolved
  - key: test-flags-bound-leaves-real-reads
    rounds: [1]
    status: resolved
  - key: approve-pending-skips-link-line-and-note
    rounds: [1]
    status: resolved
  - key: package-names-unchecked-from-store-and-record
    rounds: [1]
    status: resolved
  - key: testhost-builds-host-without-hubfacts
    rounds: [1]
    status: resolved
  - key: trust-way-forwards-still-prerequisite
    rounds: [1]
    status: resolved
  - key: card6-search-misses-farmdoc
    rounds: [1]
    status: resolved
  - key: two-tier-test-packages-name-no-files
    rounds: [1]
    status: resolved
  - key: card5-test-calls-later-card-needsapproval
    rounds: [2]
    status: resolved
  - key: card2-test-needs-card5-package-recording
    rounds: [2]
    status: resolved
  - key: release-key-made-after-approval-never-offered
    rounds: [2]
    status: resolved
  - key: link-resends-whole-release-every-recheck
    rounds: [2]
    status: resolved
  - key: release-link-tier1-test-cannot-connect-or-finish
    rounds: [2]
    status: resolved
  - key: test-flags-unbounded-off-loopback
    rounds: [2]
    status: resolved
---
Round 1 raised 16 findings and round 2 resolved 14. Round 2 raised 6 new BLOCKING findings, and the two persisting ones (package added after approval, hubs subset leaving a hub unanswered) stayed open. Round 3 found no findings and resolved F17 to F24, so every key is now resolved.
