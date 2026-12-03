---
round: 1
focus:
  - "internal/farmserve/update.go and update_integration_linux_test.go: does the probe retry loop end on the probe's bound and on the event it needs (the binary freeing), and does the test still check the waits between refused starts without a time dependence that load can outrun?"
  - "internal/farmlisten/drain.go and run.go, cmd/lymfarm/main.go: with the test wait unset, does every production wait keep its value, and is an invalid value (non-positive or unparsable) warned about and ignored on every path that reads it?"
  - "internal/gatecli/pair.go and farm.go: does LYM_FARM_TEST_WAIT replace only the pair's wait for a draining listener, and can it leak into a non-test path?"
  - "Scope against the decision record: the Fix bullets name the farmserve wait, settable listener and server waits, and gatecli timings; does the diff change anything beyond them, and is the timing step left to the change description per the added decision?"
  - "Root-Cause trailer on 8dfba8a5c: does it name the defect the update.go change removes?"
  - "Test economy in the gatecli and farmserve test changes: any new test duplicating coverage, or an assertion that widened an existing check?"
---

Round 1 focus set from the decision record and the diff stat.
