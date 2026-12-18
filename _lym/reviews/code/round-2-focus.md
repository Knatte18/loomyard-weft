---
round: 2
focus:
  - "internal/shuttleengine/tenter.go checkStart and internal/shuttleengine/tenterreach.go tentGuards: once the fix lands, does a tented start under the shipped policy (internal/tenting/agentpolicy/grants.yaml grants read and write on ${account_dir}, which lies at claude-tent/<n> under the guarded user state directory) pass checkStart, and is any other write grant of the policy left that still lands beneath a guarded directory?"
  - "internal/tenting/writeprobe.go probeScript and its walk beneath a guarded directory: if the fix prunes or skips a granted write directory, does the pruning exclude only that directory and never a path the tent could write that is not granted, and does the changed test in internal/tenting/agentpolicy_hub_linux_test.go fail when the pruning is removed?"
  - "internal/tenting/writeprobe.go probeScript stat handling: when stat fails for one entry of a batch, or a path holds a newline, is the failure still reported without counting entries that did not fail, and does it fail closed?"
  - "_lym/landing/summary.md: do its cost claim for a passing start and its check by hand match what checkStart and the walk now do for writable private guarded directories?"
---

Focus restates the round 1 areas by site, for a reviewer who has not seen that round.
