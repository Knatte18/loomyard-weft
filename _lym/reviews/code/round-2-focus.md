---
round: 2
focus:
  - "internal/farmserve/probe_integration_linux_test.go `TestStartProbes`: does a row reach each refusal return of `probeNamespaces` and of `probeClosedPort` (internal/farmserve/probe.go), including the accepted branch where the dial succeeds?"
  - "internal/farmserve/probe.go `probeClosedPort`: does the mirrored-networking way forward appear only for a timed-out connect, with any other dial error reported under its own cause?"
---

Focus covers the test-coverage and error-classification points of the probe code.
