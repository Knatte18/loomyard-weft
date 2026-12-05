---
round: 2
entries:
  - key: pytest-junit-farm-return
    status: closed
    finding: F16
    reason: "D3 in _lym/discussion/decision-record.md now names the carrier: the hub renders --junit-xml=\"$LYM_JUNIT_FILE\" (a farmwire constant), the farm sets it via gaterun.FinalEnv.Set to a file in the run's temp dir, only {args} carries it, farmBar keeps multi-invocation junit tiers local, and results ride in chunk frames ahead of the result."
  - key: red-first-collection-error-exit-2
    status: closed
    finding: F17
    reason: "Constraints now give pytest 9.1.1's file-path (exit 2) and node-id (exit 4, XML holds the collection failure) paths, D4 drops the exit-1 claim, counts a collection failure error as red at any exit code, names the kept per-invocation JUnit file as the judge's channel, and the tier1 acceptance row reads exit 4 with the collection error in the XML."
---
