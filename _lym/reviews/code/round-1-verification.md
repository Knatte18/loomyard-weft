---
round: 1
entries:
  - key: viewcli-test-asserts-old-no-prime-text
    status: closed
    finding: F1
    reason: "7324d41d9 and c8cfad4a5 set the TestListHubs cause literal in internal/viewcli/hubs_test.go to the current zero-prime text of PrimeOfHub plus the page suffix; lym gate test --tier 1 ./internal/viewcli passes at d7818a3fb."
---
