---
round: 2
focus:
  - "internal/sandboxhub/runner.go#Run: when the daemon's context ends while a sandbox child is running, whether the child then exits 0 inside childStopGrace or is ended by SIGTERM, what is the caller told, does it name the stop, and does it match D7's rule to check with the row's read before a retry, given that the child's write may have landed?"
  - "docs/overview.md, the internal/creelengine module row and the creel paragraph that begins its list with the daemon socket's broker verbs: do both lists, and the sentences around them, agree with the broker verbs the diff declares, broker-sandbox included?"
  - "internal/creelcli/smoke_broker_sandbox_test.go#checkSandboxIsDrivenThroughTheBroker, subtest ADriftDeferOfASandboxRunPassesItsCallerCheck: does it fail when the call never reaches the drift defer child (an unreachable broker, or a JSON error envelope from sandboxcli) and when drift defer's caller check refuses a sandbox caller?"
---
