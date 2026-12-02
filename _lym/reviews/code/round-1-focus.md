---
round: 1
focus:
  - "internal/configengine/newerbuild.go and internal/gateslot/config.go: does the newer-build check compare the hub's build stamp against the running build correctly, and fail safe when the stamp is absent, unreadable or equal, so an invalid value from a same-or-older build is never classed as build skew?"
  - "internal/gateslot/pool.go and runlog.go: does the kept-limits fallback on a failed read stay correct when the first read fails, when KeepLimits was never called, and across concurrent slot waits; does the warning name the refusal; can a genuinely invalid config be masked after the start-time load?"
  - "internal/verifytree/verify.go, internal/gatecli/run.go and internal/landingshed/verifygate.go: does the config refusal line reach ConfigRefused only for a present gate config that failed to load, never for a real test failure; does the single re-run on the current binary halt on the second refusal with no fixer turn charged; are the exit codes and refusal envelope unchanged for other callers?"
  - "internal/loomcli/halt.go and internal/loomengine/anomaly.go: does a halt on NewerBuildError carry the build-skew anomaly the same way as the newer board stencil case, and is no other halt reclassed?"
  - "Scope against the decision record: the record's Goal lists the old-build-reads-new-config fix, the gate-scope validation at gate start the issues ask for, and the reinterpret-forward-to-default doc widening; check each is landed in the diff and that nothing unlicensed was added."
  - "pattern/PATTERN-config-layers.md, internal/configreg/configreg.go and doc.go: does the widened reinterpretation rule match the code in internal/gateslot/reinterpret.go, and do the touched package docs state the new behaviour without naming tooling?"
  - "Test economy and Root-Cause trailers: do the new tests in newerbuild_test.go, pool_test.go, verifygate_test.go, halt_test.go and the integration tests guard behaviour that broke, without duplicating each other; does each Root-Cause trailer name a defect the diff removes?"
---

Seed focus for round 1, from the review range and the commit messages.
