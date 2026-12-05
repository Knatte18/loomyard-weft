---
round: 1
focus:
  - "internal/testkit/farmkit/farmkit.go `StartOnAddressFrom`: does the retry loop still end on a non-EADDRINUSE failure and bound a port range that keeps being taken, and does `StartOnFreePort` behave as before?"
  - "internal/farmserve/update_integration_linux_test.go: with `addressBelowEphemeralPorts` as the drawer, does each retry draw a new port and keep the address free for the listener's restart, as the comments there say?"
  - "internal/farmserve/testdata/busyspin/main.go with the `ACPUWatchdogQuit` row: does the CPU watchdog measure the whole process's CPU, so the spinner's threads together reach 90 percent of a core, and does the row still quit it by name `busyspin.test`?"
  - "internal/farmserve/runner_integration_linux_test.go `buildTestdataCommand`: do the build paths, the static build and the cleanup of a leftover spinner match what the old inline build and the old row did?"
  - "Commit trailers: does each `Root-Cause:` name the defect its diff removes, and do the commit messages claim anything that carries no before and after figures?"
---

Both fixes are test-side races with no production change.
The decision record's `No test seam` entry covers the missing red-first test.
