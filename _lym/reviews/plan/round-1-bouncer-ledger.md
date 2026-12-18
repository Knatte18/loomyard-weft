---
round: 1
ledger:
  - key: approval-not-bound-to-shown-offer
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: package-added-after-approval-never-recorded
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: held-link-never-exchanges-again
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: token-offer-carries-no-hubs
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: own-user-offer-row-needs-real-sshd
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hubs-subset-pending-offer-recurs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: hello-name-unbound-and-lock-files-leak
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: open-link-survives-revoke
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pair-can-hold-two-links
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: test-flags-bound-leaves-real-reads
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: approve-pending-skips-link-line-and-note
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: package-names-unchecked-from-store-and-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: testhost-builds-host-without-hubfacts
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: trust-way-forwards-still-prerequisite
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: card6-search-misses-farmdoc
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: two-tier-test-packages-name-no-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger) raised 16 findings: 4 BLOCKING (F1 to F4), 8 MEDIUM and 4 LOW. The BLOCKING ones concern the pending-offer approval binding (F1), packages added after approval (F2), the held link never re-exchanging offers or releases (F3), and token-flow offers carrying no hubs (F4). The MEDIUM design findings concern link lifecycle and uniqueness (F8, F9), declined hubs (F6), hello-name binding (F7), test-flag bounds (F10) and unchecked package names (F12). Keys map to F1..F16 in review order.
