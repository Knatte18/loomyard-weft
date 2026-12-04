---
round: 2
focus:
  - "Flag name: in cmd/lymfarm/main.go serveOptions and the gatecli integration tests that start a farm server, is the `-test-toolchains` flag name written once as a named constant, or still as repeated literals?"
  - "Serving lock: in internal/farmserve/serve_test.go TestRun, does a test fail if serveHeld stops holding the toolchain parent's live lock shared while Run serves, or releases it early?"
  - "Store lock: in internal/farmserve/toolchainstore_test.go, does a test fail if storeToolchain stops waiting on the toolchain parent's store lock while another holder has it?"
---

Each entry restates the site and the question; none pre-states a verdict.
