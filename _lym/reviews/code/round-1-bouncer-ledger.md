---
round: 1
ledger:
  - key: ssh-link-records-invalid-ip-destination
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ssh-close-kills-before-block-verdict-forwarded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: meeting-test-missing-blocked-node-new-name
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: refused-login-names-nonexistent-farm-flag
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-rename-strands-peer-key
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-refusals-narrow-farm-for-all
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: peer-list-shows-ssh-link-as-tailnet
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-feed-clears-destination-on-sender
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-rule-worded-two-ways
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: leftover-offer-wording
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: sandbox-exclusion-reason-typo
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: test-names-still-say-approved
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round. The reviewer approved the diff and found that it builds every decision of the record, with 12 findings left open.

- **SSH links:** three findings concern them: the recorded destination, the lost block verdict and the kind `lym peer list` shows.
- **Operator-facing text:** one message names a missing flag, and the refusals on a farm-for-all machine suggest a command that narrows the role.
- **State handling:** a failed rename can strand a key, and a stale status feed can clear a recorded destination.
- **Tests and wording:** one acceptance case is missing from the meeting test, and the rest are wording, a typo and test names.

The review says the findings on code behaviour other than the test gap and the flag name rest on reading the code, and none was reproduced by a run.
