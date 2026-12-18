---
round: 1
focus:
  - "internal/testkit/costkit/kernel_linux.go: does it read rchar, wchar, syscr and syscw from /proc/self/io and the six getrusage(RUSAGE_CHILDREN) counts as the record asks, and does PR_SET_CHILD_SUBREAPER get set once, safely, so daemonized children are reaped and counted?"
  - "internal/testkit/costkit/kernel_other.go and costkit.go: on non-Linux builds, do the counts degrade without breaking the build or the existing counts, and do the two build variants expose the same API?"
  - "internal/testcost, internal/gateslot/baseline.go, internal/gatecli: do the new counts reach `lym test cost:` lines, package-baselines.json and the gate report's package_costs, and are they recorded and reported but not gated, as the record says until spread is known?"
  - "Baseline compatibility: do old baseline files without the new fields still load, and do zero or missing values avoid false ratchet failures? Do the tests in baseline_test.go check this?"
  - "docs/research/speed/kernel-count-spread-2026-12-18.md: does the report cover ten tier2 runs of one package on Neve with --host local, give each count's spread beside CPU time's, and match the commands and figures it cites? Is README.md updated to match?"
  - "pattern/PATTERN-child-processes.md, PATTERN-test-isolation.md and PATTERN-test-speed.md: do the PATTERN edits agree with the code, and does anything the subreaper change affects remain undocumented?"
  - "kernel_linux_test.go, kernel_other_test.go and costkit_test.go: do the tests check what they claim, such as a daemonized child being counted, or do they pass on any value? Are they economical, with no sleeps and little process spawning?"
---

Seed focus for round 1. Entries name where to look and which question to settle. They set no verdict.
