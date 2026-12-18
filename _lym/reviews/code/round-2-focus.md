---
round: 2
focus:
  - "internal/gatecli/counters.go, variable missingCapabilitySkip: does the set of matched skip reasons cover the host-capability skips elsewhere in the repository that name a property of the host (unprivileged network or PID namespace refused, cpu controller not handed over, no memory.events, no cgroup v2 path), such as those in internal/creelengine/peer_netns_linux_test.go, lymnet/farmlisten/tentpeer_linux_test.go, internal/shuttleengine/claudeengine/resume_linux_test.go, internal/proc/memorycap_linux_test.go, internal/gatecli/tierrun_memorycap_linux_test.go and internal/proc/processscope_state_linux_test.go, or leave tests skipped on a farm peer with no local rerun?"
  - "docs/gate-farm.md around lines 605-607 against internal/gatecli/counters.go and internal/gatecli/farmdoc.go: does the doc's list of skip reasons that send a test to the local rerun match every phrase missingCapabilitySkip matches, and does each added test row in internal/gatecli/counters_test.go match a phrase in the variable?"
  - "internal/gatecli/farmpython_integration_linux_test.go requireManagedPython against the counter's matching of a test's latest printed line only: is the no-uv-managed-CPython phrase always the last line the test prints before it skips?"
---

Focus targets the round-1 gating design finding and the places the fix touches.
