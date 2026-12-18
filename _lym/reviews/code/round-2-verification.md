---
round: 2
entries:
  - key: network-module-rule-third-interface
    status: closed
    finding: F1
    reason: "Commit 17ad48e7d rewords the Rule line in pattern/PATTERN-network-module.md:8 and the PATTERN.md:8 entry to 'its API and its interfaces', with no count."
  - key: double-carrier-post-time-id-clash
    status: closed
    finding: F2
    reason: "Commit 99c56beca drops the exact post-time match from the DeliverMachine id-clash test, and f1f713371 replaces it with a two-hour bound (internal/creelengine/machineinbound.go:107-108), so the relay's copy with a later post time is answered with the held id. The row AMessageThePeerProgramDeliveredIsStoredOnceWhenTheRelayBringsItToo now delivers the relay's copy a minute later, and the clash wording and docs were updated."
---
