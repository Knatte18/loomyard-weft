---
round: 2
focus:
  - "In internal/loomcli/smoke_prebootstrap_integration_test.go, TestLoomFailedReedUpRefuses: settle whether each start case still proves that loom start reconciles the hub config (writes the build stamp) before reed Up refuses, given that the resume subtest runs earlier and stamps the hub."
  - "In the same test, settle whether requireStartRefusal ties each start refusal to the bad reed config rather than accepting any ok:false refusal, given that the llm-driver start runs on a pair whose status file the go-driver start already committed."
  - "In _lym/landing/summary.md, settle whether the claim about keeping assertions when the bad-reed tests were folded is still true of the test as the diff leaves it."
---

Both entries target the fold of the bad-reed start cases onto one shared pair.
