---
round: 3
focus:
  - "Card 7 (_lym/plan/07-farm-server-policy.md), internal/farmserve scheduler.report: the card gives report a peer parameter that filters holders and queued entries by the caller-key prefix <peer>/. Grep internal/farmserve for every caller of report() in test and non-test files, including scheduler_test.go, connection_test.go, update_test.go and runsession_integration_linux_test.go. Settle whether the card lists or states the change for every caller, so the package compiles and no caller's assertion goes blind because its caller key (hub, hub#<n>) is hidden by the prefix filter."
  - "Card 7: the card states that scheduler.report with an empty peer returns the unfiltered farm. Settle whether that rule is stated in the card, is consistent with the peer cap in connection.queueReport, and is reached by production callers only with a non-empty peer, given checkServable's refusal of an empty Peer."
---

Round 3 re-reads only the part of card 7 that round 2's fix touched.
