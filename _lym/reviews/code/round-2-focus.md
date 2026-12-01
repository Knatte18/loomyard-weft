---
round: 2
focus:
  - "Test support under internal/testkit/farmkit and internal/farmserve test files: does any /proc/[0-9]*/cmdline scan exist more than once across packages, against PATTERN-test-isolation's one-kit rule?"
  - "internal/farmserve/namespace_linux.go reapUntil and RunInit: does every commit of the range that makes the init wait through syscall.Wait4(-1) carry a Pattern-Departure trailer naming PATTERN-child-processes, with a reason that holds?"
  - "internal/gatecli/farmrun_integration_linux_test.go and internal/farmlisten/socket_integration_linux_test.go: after each run's command ends, does the process-end check match the long-lived process itself and not only a wrapping shell, as the same checks did at the review base, or does a Loosened-Check trailer name the change with a measured cause?"
  - "cmd/lymfarm/main.go serveCommand, Options.SharedUserNamespace and launch.sharedUserNamespace: do the gatecli farm tests still run the runner in the nested user namespace, with the shared-namespace fallback taken only when the kernel refuses the nested one, as the decision record's Constraints say?"
  - "internal/farmserve/serve.go, ramroot.go and namespace_linux.go in root mode: can the run user exec the server binary through /proc/self/exe, write into shared prebuilt, gocache and gomodcache content left by an earlier server, and does the install directory end root-only whatever the RAM root's setup does?"
  - "internal/farmserve/namespace_linux.go readOnlyRemounts, parseMountTable and remountFlags: does a test pin each skip rule, the octal unescape and the kept-flag set, and does the bind remount keep each mount's other flags?"
---

Targets the round after round 1.
Each entry names a place and the question to settle; none caps a severity or states a verdict.
